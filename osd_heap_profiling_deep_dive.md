# OSD Heap Profiling — Deep-Dive, Line-by-Line Guide

> **Audience**: Complete beginner to Ceph internals, TCMalloc, and memory profiling.
> **Scope**: Only OSD-directory files (`src/osd/*`). Perfglue implementation is
> summarised where needed but the focus is on the **OSD code that uses it**.

---

## Table of Contents

1. [Quick Orientation — How the Pieces Fit Together](#1-quick-orientation)
2. [File 1: `src/osd/CMakeLists.txt` — Linking the Profiler](#2-cmakeliststxt)
3. [File 2: `src/osd/OSD.cc` — The One File That Does Everything](#3-osdcc)
   - 3a. The `#include`
   - 3b. The `OSDSocketHook` Class
   - 3c. `set_up_admin_socket()` — Registering **Three** Heap Commands
   - 3d. `OSD::asok_command()` — The Main Dispatcher
   - 3e. `set_heap_property` Handler — Direct TCMalloc Property Access
   - 3f. `get_heap_property` Handler — Reading TCMalloc Properties
   - 3g. `heap` Handler — Dispatching to `ceph::osd_cmds::heap()`
   - 3h. `ceph::osd_cmds::heap()` — The Full Implementation
4. [End-to-End Flow: `ceph tell osd.0 heap dump`](#4-end-to-end-flow)
5. [End-to-End Flow: `ceph tell osd.0 set_heap_property`](#5-set-property-flow)
6. [OSD vs MDS — Key Differences in Heap Profiling](#6-osd-vs-mds)
7. [TCMalloc API Glossary — Functions Used by OSD](#7-glossary)
8. [How to Read a Heap Profile Output](#8-reading-profiles)
9. [Common Pitfalls & Gotchas](#9-pitfalls)

---

<a id="1-quick-orientation"></a>
## 1. Quick Orientation — How the Pieces Fit Together

The OSD's heap profiling has **three** separate admin commands (the MDS only has one):

```
┌──────────────────────────────────────────────────────────────────────┐
│                     Admin Socket Commands                           │
│                                                                      │
│  1. "heap <subcommand>"          ← same as MDS                      │
│  2. "set_heap_property <p> <v>"  ← OSD-only                         │
│  3. "get_heap_property <p>"      ← OSD-only                         │
│                                                                      │
│  All registered in OSD::set_up_admin_socket()                        │
│  All handled in OSD::asok_command()                                  │
└──────────────────────────────────────────────────────────────────────┘

Flow for "heap" commands:
┌─────────────────────────────────────────────────────────────────┐
│  Operator types:  ceph tell osd.0 heap dump                    │
│                          │                                      │
│                          ▼                                      │
│               AdminSocket (common library)                      │
│                          │                                      │
│                          ▼                                      │
│              OSDSocketHook.call_async()                         │
│                          │                                      │
│                          ▼                                      │
│           OSD::asok_command()                                   │
│                          │                                      │
│                          ▼                                      │
│      ceph::osd_cmds::heap()  ◄── checks ceph_using_tcmalloc()  │
│                          │                                      │
│                          ▼                                      │
│     ceph_heap_profiler_handle_command()    (in perfglue library) │
│                          │                                      │
│                          ▼                                      │
│           TCMalloc APIs (HeapProfilerDump, etc.)                │
└─────────────────────────────────────────────────────────────────┘
```

> 📖 **Background — What is the AdminSocket?**
> Every Ceph daemon opens a Unix domain socket (usually at
> `/var/run/ceph/ceph-osd.0.asok`). The `ceph tell` CLI connects to this
> socket and sends a JSON command. The daemon's `AdminSocket` class receives
> it, looks up which "hook" is registered for that command name, and calls
> that hook. In the OSD, the hook is `OSDSocketHook`.

---

<a id="2-cmakeliststxt"></a>
## 2. File 1: `src/osd/CMakeLists.txt` — Linking the Profiler

**Full path**: `src/osd/CMakeLists.txt` (92 lines)

**Role**: Defines the `osd` static library and links it to the `heap_profiler`
library — this is how TCMalloc gets baked into the OSD binary.

### The profiling-relevant lines

```cmake
add_library(osd STATIC ${osd_srcs})
target_link_libraries(osd
  PUBLIC dmclock::dmclock Boost::MPL
  PRIVATE
    legacy-option-headers
    os heap_profiler cpu_profiler ${FMT_LIB} ${CMAKE_DL_LIBS})
```

**Line-by-line:**

```cmake
add_library(osd STATIC ${osd_srcs})
```

Creates a static library called `osd` from all the `.cc` files listed in
`${osd_srcs}` (which includes `OSD.cc` — the main file we care about).

> 📖 **Background — Static library**: A `.a` file whose compiled object files
> get merged into the final `ceph-osd` binary at link time. Not loaded at
> runtime like a `.so` shared library.

```cmake
    os heap_profiler cpu_profiler ${FMT_LIB} ${CMAKE_DL_LIBS})
```

**`heap_profiler`** is the key dependency. This library is defined in
`src/perfglue/CMakeLists.txt` and contains either:
- **`heap_profiler.cc`** (real TCMalloc wrapper) — when built with `-DALLOCATOR=tcmalloc`
- **`disabled_heap_profiler.cc`** (stub/no-op) — when built with any other allocator

**The linkage chain**: `osd` → `heap_profiler` → `gperftools::tcmalloc`.
When the final `ceph-osd` binary is assembled, **TCMalloc replaces the default
`malloc`/`free`/`new`/`delete`** for the entire process. Every memory allocation
in the OSD (including BlueStore, the PG log, the ObjectStore cache, etc.) goes
through TCMalloc.

> ⚠️ **Gotcha**: If you build Ceph with `-DALLOCATOR=libc`, the OSD will use
> glibc's allocator. All heap commands return `"could not issue heap profiler
> command -- not using tcmalloc!"`.

---

<a id="3-osdcc"></a>
## 3. File 2: `src/osd/OSD.cc` — The One File That Does Everything

**Full path**: `src/osd/OSD.cc` (11842 lines)

**Role**: This is the **monolithic OSD implementation file**. It contains the
main daemon logic, admin socket handling, and — critically — ALL of the OSD's
heap profiling code. Unlike the MDS (which splits its header include and
periodic release across `MDSDaemon.cc` and `MDCache.cc`), the OSD keeps
everything in one file.

There are **five** distinct heap-related sections:
1. The `#include` (line 133)
2. The `OSDSocketHook` class (lines 2665-2689)
3. Admin socket registration for 3 commands (lines 4154-4395)
4. The main dispatcher's heap handlers (lines 2999-3041, 3171-3175)
5. The `ceph::osd_cmds::heap()` function (lines 11810-11841)

---

<a id="3a-include"></a>
### 3a. The `#include` (line 133)

```cpp
#include "perfglue/heap_profiler.h"
```

**What it does**: Brings in the declarations of all `ceph_heap_*` functions:
`ceph_using_tcmalloc()`, `ceph_heap_profiler_handle_command()`,
`ceph_heap_set_numeric_property()`, `ceph_heap_get_numeric_property()`, etc.

**Why it's at line 133**: It's grouped with other "glue" includes —
line 132 has `"perfglue/cpu_profiler.h"`. These include the performance
monitoring wrappers.

**Context**: The header file is at `src/perfglue/heap_profiler.h`. It declares
a uniform API that works regardless of whether TCMalloc is actually linked.
Stub implementations (in `disabled_heap_profiler.cc`) simply return `false` or
do nothing.

---

<a id="3b-hook"></a>
### 3b. The `OSDSocketHook` Class (lines 2665-2689)

This class bridges the AdminSocket framework to the OSD. It's nearly identical
to the MDS's `MDSSocketHook`:

```cpp
class OSDSocketHook : public AdminSocketHook {
  OSD *osd;
public:
  explicit OSDSocketHook(OSD *o) : osd(o) {}
  int call(std::string_view prefix, const cmdmap_t& cmdmap,
	   const bufferlist& inbl,
	   Formatter *f,
	   std::ostream& ss,
	   bufferlist& out) override {
    ceph_abort("should use async hook");
  }
  void call_async(
    std::string_view prefix,
    const cmdmap_t& cmdmap,
    Formatter *f,
    const bufferlist& inbl,
    asok_finisher on_finish) override {
    try {
      osd->asok_command(prefix, cmdmap, f, inbl, on_finish);
    } catch (const TOPNSPC::common::bad_cmd_get& e) {
      bufferlist empty;
      on_finish(-EINVAL, e.what(), empty);
    }
  }
};
```

**Line-by-line:**

| Line | Code | Explanation |
|------|------|-------------|
| `class OSDSocketHook : public AdminSocketHook` | Inherits from AdminSocketHook — the base class expected by the AdminSocket framework. |
| `OSD *osd;` | Raw pointer to the OSD instance. Used to call `osd->asok_command(...)`. |
| `explicit OSDSocketHook(OSD *o) : osd(o) {}` | Constructor stores the OSD pointer. `explicit` prevents accidental implicit conversions. |
| `int call(...)` ... `ceph_abort("should use async hook");` | The sync callback. **Never used** — OSD exclusively uses async. If called, it aborts to flag the programming error. |
| `void call_async(...)` | The async callback. When AdminSocket receives a command, it calls this. The method forwards to `OSD::asok_command()`. |
| `try { ... } catch (const ... bad_cmd_get& e)` | **OSD-specific improvement over MDS**: wraps the call in a try/catch. If the command handler tries to access a missing parameter, it catches the exception and returns a clean `-EINVAL` error instead of crashing. The MDS doesn't have this protection at the hook level. |

---

<a id="3c-register"></a>
### 3c. `set_up_admin_socket()` — Registering Three Heap Commands

The OSD registers **three** heap-related commands (the MDS only registers one).
Let's examine each:

#### Command 1: `set_heap_property` (lines 4154-4159)

```cpp
  r = admin_socket->register_command("set_heap_property " \
				     "name=property,type=CephString " \
				     "name=value,type=CephInt",
				     asok_hook,
				     "update malloc extension heap property");
  ceph_assert(r == 0);
```

| Component | Value | Meaning |
|-----------|-------|---------|
| Command prefix | `"set_heap_property"` | Matches `ceph tell osd.0 set_heap_property ...` |
| `name=property,type=CephString` | First arg: a TCMalloc property name like `"generic.current_allocated_bytes"` |
| `name=value,type=CephInt` | Second arg: the value to set (integer) |
| Help text | `"update malloc extension heap property"` | Explains this is for TCMalloc's MallocExtension |

> 📖 **Background — MallocExtension properties**: TCMalloc exposes internal
> settings via string-keyed properties. Examples:
> - `"generic.current_allocated_bytes"` — bytes currently allocated
> - `"generic.heap_size"` — total heap size
> - `"tcmalloc.max_total_thread_cache_bytes"` — max thread cache size
>
> You can read them with `get_heap_property` and (some of them) write with
> `set_heap_property`. This gives operators fine-grained control over TCMalloc's
> behavior at runtime.

#### Command 2: `get_heap_property` (lines 4161-4165)

```cpp
  r = admin_socket->register_command("get_heap_property " \
				     "name=property,type=CephString",
				     asok_hook,
				     "get malloc extension heap property");
  ceph_assert(r == 0);
```

Same as `set` but only takes the property name. Returns its current value.

#### Command 3: `heap` (lines 4388-4395)

```cpp
  r = admin_socket->register_command(
    "heap " \
    "name=heapcmd,type=CephChoices,strings="				\
    "dump|start_profiler|stop_profiler|release|get_release_rate|set_release_rate|stats " \
    "name=value,type=CephString,req=false",
    asok_hook,
    "show heap usage info (available only if compiled with tcmalloc)");
  ceph_assert(r == 0);
```

This is **identical** to the MDS's registration. Same subcommands, same
parameter schema. Let's break it down:

| Part | Meaning |
|------|---------|
| `"heap "` | Command prefix |
| `name=heapcmd,type=CephChoices,strings=dump|start_profiler|...` | First arg must be one of the listed subcommands. AdminSocket rejects invalid ones before they reach the handler. |
| `name=value,type=CephString,req=false` | Optional second arg (for `set_release_rate`) |
| `"show heap usage info (available only if compiled with tcmalloc)"` | Help text warning about the TCMalloc requirement |

---

<a id="3d-dispatcher"></a>
### 3d. `OSD::asok_command()` — The Main Dispatcher

The OSD's `asok_command` is the central routing function for all admin socket
commands. It uses a long if/else-if chain comparing the `prefix` (command name)
to route each command. Here are the three heap-related branches:

---

<a id="3e-set-heap"></a>
### 3e. `set_heap_property` Handler (lines 2999-3022)

```cpp
  } else if (prefix == "set_heap_property") {
    string property;
    int64_t value = 0;
    string error;
    bool success = false;
    if (!cmd_getval(cmdmap, "property", property)) {
      error = "unable to get property";
      success = false;
    } else if (!cmd_getval(cmdmap, "value", value)) {
      error = "unable to get value";
      success = false;
    } else if (value < 0) {
      error = "negative value not allowed";
      success = false;
    } else if (!ceph_heap_set_numeric_property(property.c_str(), (size_t)value)) {
      error = "invalid property";
      success = false;
    } else {
      success = true;
    }
    f->open_object_section("result");
    f->dump_string("error", error);
    f->dump_bool("success", success);
    f->close_section();
```

**Line-by-line walkthrough:**

```cpp
  } else if (prefix == "set_heap_property") {
```

Matches when the command is `set_heap_property`.

```cpp
    string property;
    int64_t value = 0;
    string error;
    bool success = false;
```

Declares local variables. `success` starts `false` — it only becomes `true`
if everything works.

```cpp
    if (!cmd_getval(cmdmap, "property", property)) {
      error = "unable to get property";
      success = false;
```

Tries to extract the `property` argument. If missing, sets an error.

```cpp
    } else if (!cmd_getval(cmdmap, "value", value)) {
      error = "unable to get value";
      success = false;
```

Tries to extract the `value` argument.

```cpp
    } else if (value < 0) {
      error = "negative value not allowed";
      success = false;
```

**Validation**: TCMalloc properties are unsigned. Negative values don't make
sense. This prevents accidental misuse.

```cpp
    } else if (!ceph_heap_set_numeric_property(property.c_str(), (size_t)value)) {
      error = "invalid property";
      success = false;
```

**The actual TCMalloc call.** `ceph_heap_set_numeric_property()` is a wrapper
that calls `MallocExtension::instance()->SetNumericProperty(property, value)`.
It returns `false` if:
- TCMalloc is not linked (stub implementation)
- The property name is invalid
- The property is read-only

```cpp
    } else {
      success = true;
    }
```

If everything worked, mark success.

```cpp
    f->open_object_section("result");
    f->dump_string("error", error);
    f->dump_bool("success", success);
    f->close_section();
```

**Structured JSON output.** Unlike the `heap` command (which returns plain
text), the property commands return structured JSON:

```json
{
  "result": {
    "error": "",
    "success": true
  }
}
```

This makes them machine-parseable.

**Example usage:**
```bash
# Set TCMalloc's maximum thread cache size to 64MB
ceph tell osd.0 set_heap_property tcmalloc.max_total_thread_cache_bytes 67108864
```

---

<a id="3f-get-heap"></a>
### 3f. `get_heap_property` Handler (lines 3023-3041)

```cpp
  } else if (prefix == "get_heap_property") {
    string property;
    size_t value = 0;
    string error;
    bool success = false;
    if (!cmd_getval(cmdmap, "property", property)) {
      error = "unable to get property";
      success = false;
    } else if (!ceph_heap_get_numeric_property(property.c_str(), &value)) {
      error = "invalid property";
      success = false;
    } else {
      success = true;
    }
    f->open_object_section("result");
    f->dump_string("error", error);
    f->dump_bool("success", success);
    f->dump_int("value", value);
    f->close_section();
```

Nearly identical to `set_heap_property` but:
- No `value` input parameter
- Calls `ceph_heap_get_numeric_property()` which reads the current value
- Outputs the value in the JSON response

```cpp
    f->dump_int("value", value);
```

This adds a `"value"` field to the response:

```json
{
  "result": {
    "error": "",
    "success": true,
    "value": 67108864
  }
}
```

**Example usage:**
```bash
# See how much memory is currently allocated
ceph tell osd.0 get_heap_property generic.current_allocated_bytes

# See total heap size
ceph tell osd.0 get_heap_property generic.heap_size
```

---

<a id="3g-heap-dispatch"></a>
### 3g. `heap` Handler in the Dispatcher (lines 3171-3175)

```cpp
  else if (prefix == "heap") {
    std::stringstream outss;
    ret = ceph::osd_cmds::heap(*cct, cmdmap, outss, ss);
    outbl.append(outss);
  }
```

**Line-by-line:**

```cpp
  else if (prefix == "heap") {
```

Matches `ceph tell osd.0 heap <subcommand>`.

```cpp
    std::stringstream outss;
```

Creates a stringstream for the command's output (stats text, etc.).

```cpp
    ret = ceph::osd_cmds::heap(*cct, cmdmap, outss, ss);
```

**Calls the dedicated `heap()` function** (defined at the bottom of OSD.cc).
This is different from the MDS, which inlines the logic directly in
`asok_command()`. The OSD extracts it into a separate function in the
`ceph::osd_cmds` namespace.

**Parameters:**
- `*cct` — the CephContext (global config/state)
- `cmdmap` — parsed command arguments
- `outss` — output stream (for normal output)
- `ss` — error stream (for error messages)

**Returns**: 0 on success, negative error code on failure.

```cpp
    outbl.append(outss);
```

Appends the output text to the response bufferlist.

> **Design note**: The OSD passes two streams (`outss` for output, `ss` for
> errors). The MDS only uses one (`outss`) and puts the error in a separate
> string checked by return code. This means the OSD's error messages can
> co-exist with any partial output.

---

<a id="3h-heap-impl"></a>
### 3h. `ceph::osd_cmds::heap()` — The Full Implementation (lines 11810-11841)

This is the complete `heap()` function. Let's go through every line:

```cpp
namespace ceph::osd_cmds {

int heap(CephContext& cct,
         const cmdmap_t& cmdmap,
         std::ostream& outos,
         std::ostream& erros)
{
```

**Function signature**: 
- Returns `int` (0 for success, negative errno for failure)
- Takes the CephContext, the parsed command map, and two output streams

**Namespace**: `ceph::osd_cmds` — a dedicated namespace for OSD command
implementations. This keeps them separate from the OSD class itself.

> 📖 **Background — namespaces**: In C++, a `namespace` groups related
> functions and classes to avoid name collisions. `ceph::osd_cmds::heap`
> won't collide with any other `heap` function in the codebase.

```cpp
  if (!ceph_using_tcmalloc()) {
        erros << "could not issue heap profiler command -- not using tcmalloc!";
        return -EOPNOTSUPP;
  }
```

**The TCMalloc guard.** Same logic as the MDS: checks whether TCMalloc is
linked. If not, writes an explicit error to the error stream and returns
`-EOPNOTSUPP`.

**Note the error message difference**: The OSD says `"could not issue heap
profiler command -- not using tcmalloc!"` while the MDS says `"not using
tcmalloc"`. Same meaning, slightly more descriptive on the OSD side.

```cpp
  string cmd;
  if (!cmd_getval(cmdmap, "heapcmd", cmd)) {
        erros << "unable to get value for command \"" << cmd << "\"";
       return -EINVAL;
  }
```

Extracts the `heapcmd` parameter (e.g., `"dump"`, `"stats"`, `"start_profiler"`).
If for some reason it's missing (shouldn't happen due to AdminSocket validation),
returns `-EINVAL`.

**Note the inconsistency**: There's a subtle formatting inconsistency in the
original code — the indentation uses spaces of varying width (8 spaces vs 7).
This is the real Ceph code.

```cpp
  std::vector<std::string> cmd_vec;
  get_str_vec(cmd, cmd_vec);
```

Splits the command string into a vector. For `"dump"` this produces `["dump"]`.

```cpp
  string val;
  if (cmd_getval(cmdmap, "value", val)) {
    cmd_vec.push_back(val);
  }
```

If there's an optional `"value"` parameter (used by `set_release_rate`),
appends it to the vector. E.g., for `set_release_rate 2.0`:
`cmd_vec` = `["set_release_rate", "2.0"]`.

```cpp
  ceph_heap_profiler_handle_command(cmd_vec, outos);
```

**The core call.** Passes the command vector and output stream to the perfglue
library. This function dispatches to the appropriate TCMalloc API:

| Subcommand | What happens |
|---|---|
| `dump` | Checks profiler running, dumps stats, writes `.heap` file |
| `start_profiler` | Calls `HeapProfilerStart()` |
| `stop_profiler` | Calls `HeapProfilerStop()` |
| `release` | Calls `MallocExtension::ReleaseFreeMemory()` |
| `get_release_rate` | Returns `MallocExtension::GetMemoryReleaseRate()` |
| `set_release_rate` | Calls `MallocExtension::SetMemoryReleaseRate()` |
| `stats` | Calls `MallocExtension::GetStats()` |

```cpp
  return 0;
}

} // namespace ceph::osd_cmds
```

Returns success. Note there's **no error handling** after
`ceph_heap_profiler_handle_command` — the function writes any errors directly
to `outos`. The OSD always returns 0 if TCMalloc is available.

---

#### Forward declaration (lines 2122-2130)

There's also a **forward declaration** of the `heap()` function near the top
of `OSD.cc`:

```cpp
// Commands shared between OSD's console and admin console:
namespace ceph::osd_cmds {

int heap(CephContext& cct,
         const cmdmap_t& cmdmap,
         std::ostream& outos,
         std::ostream& erros);

} // namespace ceph::osd_cmds
```

**Why it exists**: The `OSD::asok_command()` method (which calls `heap()`) is
defined around line 2700, but the actual `heap()` implementation is at line
11812. Without the forward declaration, the compiler would complain that
`ceph::osd_cmds::heap` is not yet declared when it's called at line 3173.

> 📖 **Background — Forward declaration**: In C++, functions must be declared
> before they're used. A forward declaration tells the compiler "this function
> exists, I'll define it later." This avoids circular dependency problems in
> large files.

---

<a id="4-end-to-end-flow"></a>
## 4. End-to-End Flow: `ceph tell osd.0 heap dump`

```mermaid
sequenceDiagram
    participant Op as Operator (CLI)
    participant Mon as ceph-mon
    participant Asok as AdminSocket (Unix socket)
    participant Hook as OSDSocketHook
    participant Cmd as OSD::asok_command()
    participant Heap as ceph::osd_cmds::heap()
    participant PG as ceph_heap_profiler_handle_command()
    participant TC as TCMalloc APIs
    participant Disk as Filesystem

    Op->>Mon: ceph tell osd.0 heap dump
    Mon->>Asok: Forward command JSON via Unix socket
    Asok->>Hook: call_async("heap", {heapcmd:"dump"}, ...)
    Hook->>Cmd: osd->asok_command("heap", cmdmap, ...)

    Cmd->>Cmd: prefix == "heap" ✓
    Cmd->>Heap: ceph::osd_cmds::heap(*cct, cmdmap, outss, ss)

    Heap->>Heap: ceph_using_tcmalloc() → true ✓
    Heap->>Heap: cmd_getval → cmd = "dump"
    Heap->>Heap: Build cmd_vec = ["dump"]
    Heap->>PG: ceph_heap_profiler_handle_command(["dump"], outos)

    PG->>TC: IsHeapProfilerRunning()
    TC-->>PG: true
    PG->>TC: MallocExtension::GetStats(buf, sizeof(buf))
    TC-->>PG: (fills buf with stats text)
    PG->>PG: Write stats to outos
    PG->>TC: HeapProfilerDump("admin request")
    TC->>Disk: Write .heap file
    TC-->>PG: (returns)

    PG-->>Heap: (returns)
    Heap-->>Cmd: return 0
    Cmd->>Cmd: outbl.append(outss)
    Cmd->>Asok: on_finish(0, "", outbl)
    Asok->>Op: Response with stats text
```

---

<a id="5-set-property-flow"></a>
## 5. End-to-End Flow: `ceph tell osd.0 set_heap_property`

This is a shorter flow unique to the OSD:

```
Operator: ceph tell osd.0 set_heap_property tcmalloc.max_total_thread_cache_bytes 67108864
                  │
                  ▼
          AdminSocket → OSDSocketHook → OSD::asok_command()
                  │
                  ▼
          prefix == "set_heap_property"
                  │
                  ▼
          cmd_getval("property") → "tcmalloc.max_total_thread_cache_bytes"
          cmd_getval("value")    → 67108864
                  │
                  ▼
          Validate: value >= 0  ✓
                  │
                  ▼
          ceph_heap_set_numeric_property("tcmalloc.max_total_thread_cache_bytes", 67108864)
                  │
                  ▼
          MallocExtension::SetNumericProperty(...) inside perfglue
                  │
                  ▼
          TCMalloc internal state updated
                  │
                  ▼
          JSON response: {"result": {"error": "", "success": true}}
```

---

<a id="6-osd-vs-mds"></a>
## 6. OSD vs MDS — Key Differences in Heap Profiling

| Feature | MDS (`MDSDaemon.cc`) | OSD (`OSD.cc`) |
|---------|---------------------|----------------|
| **Number of heap commands** | 1 (`heap`) | 3 (`heap`, `set_heap_property`, `get_heap_property`) |
| **Heap handler location** | Inline in `asok_command()` | Separate function `ceph::osd_cmds::heap()` |
| **Error handling in hook** | No try/catch | `try/catch` for `bad_cmd_get` exceptions |
| **set/get property** | Not available | Available — direct TCMalloc property access |
| **Periodic memory release** | Yes, in `MDCache::upkeep_main()` | Not in OSD code (handled by BlueStore cache management) |
| **Heap perf counter** | Yes (`l_mdm_heap` from `/proc`) | Not directly; OSD uses BlueStore's own cache metrics |
| **Error message for no TCMalloc** | `"not using tcmalloc"` | `"could not issue heap profiler command -- not using tcmalloc!"` |
| **Output format for heap** | Plain text via bufferlist | Plain text via stringstream |
| **Output format for properties** | N/A | Structured JSON |

---

<a id="7-glossary"></a>
## 7. TCMalloc API Glossary — Functions Used by OSD

### `ceph_using_tcmalloc()`

```cpp
bool ceph_using_tcmalloc();
```

| Aspect | Detail |
|---|---|
| Called at | `ceph::osd_cmds::heap()` line 11817 |
| Returns | `true` if TCMalloc is linked, `false` otherwise |
| TCMalloc API | None — compile-time constant |
| OSD uses it to | Gate all heap commands. Prevents crashes from calling nonexistent APIs. |

### `ceph_heap_profiler_handle_command()`

```cpp
void ceph_heap_profiler_handle_command(const std::vector<std::string> &cmd,
                                       std::ostream &out);
```

| Aspect | Detail |
|---|---|
| Called at | `ceph::osd_cmds::heap()` line 11836 |
| Parameters | Command vector + output stream |
| TCMalloc APIs | All of them, depending on subcommand |

### `ceph_heap_set_numeric_property()`

```cpp
bool ceph_heap_set_numeric_property(const char *property, size_t value);
```

| Aspect | Detail |
|---|---|
| Called at | `OSD::asok_command()` line 3013 |
| TCMalloc API | `MallocExtension::instance()->SetNumericProperty(property, value)` |
| Returns | `true` if the property was set, `false` if invalid/read-only |
| **OSD-only** | The MDS does not use this function |

### `ceph_heap_get_numeric_property()`

```cpp
bool ceph_heap_get_numeric_property(const char *property, size_t *value);
```

| Aspect | Detail |
|---|---|
| Called at | `OSD::asok_command()` line 3031 |
| TCMalloc API | `MallocExtension::instance()->GetNumericProperty(property, value)` |
| Returns | `true` if the property exists, `false` if invalid |
| **OSD-only** | The MDS does not use this function |

---

<a id="8-reading-profiles"></a>
## 8. How to Read a Heap Profile Output

After running:
```bash
ceph tell osd.0 heap start_profiler
# ... wait for some activity ...
ceph tell osd.0 heap dump
```

A `.heap` file is written (e.g., `/var/log/ceph/ceph-osd.0.profile.0001.heap`).
Analyze it with:

```bash
google-pprof --text /usr/bin/ceph-osd /var/log/ceph/ceph-osd.0.profile.0001.heap
```

**Example output:**
```
Total: 245.3 MB
   125.7  51.2%  51.2%    125.7  51.2% BlueStore::_buffer_cache_write
    42.3  17.2%  68.5%     42.3  17.2% rocksdb::BlockBasedTable::Open
    18.9   7.7%  76.2%     18.9   7.7% ceph::buffer::create_aligned
    15.2   6.2%  82.4%     15.2   6.2% PGLog::IndexedLog::add
    10.1   4.1%  86.5%     10.1   4.1% ceph::log::Log::create_entry
```

**Column-by-column explanation:**

| Column | Example | Meaning |
|--------|---------|---------|
| 1st number | `125.7` | **Self MB** — memory directly allocated by this function (not by functions it calls) |
| 2nd number | `51.2%` | **Self %** — what fraction of total memory this function directly allocated |
| 3rd number | `51.2%` | **Cumulative %** — running total of self % (top to bottom) |
| 4th number | `125.7` | **Total MB** — self + all allocations in functions called from this one |
| 5th number | `51.2%` | **Total %** — total as a fraction of grand total |
| Function name | `BlueStore::_buffer_cache_write` | The function that called `malloc`/`new` |

**Reading the first line**: `BlueStore::_buffer_cache_write` is directly
responsible for 125.7 MB (51.2% of all memory). This is the BlueStore write
buffer cache — the single largest memory consumer in a typical OSD.

> 📖 **Background — Self vs Total**: If function A allocates 10 MB and calls
> function B which allocates 5 MB, then A's **self** is 10 MB and A's **total**
> is 15 MB. B's self and total are both 5 MB.

---

<a id="9-pitfalls"></a>
## 9. Common Pitfalls & Gotchas

### 1. "could not issue heap profiler command -- not using tcmalloc!"

**Cause**: Ceph was built without TCMalloc.
**Fix**: Rebuild with `-DALLOCATOR=tcmalloc`:
```bash
cmake -DALLOCATOR=tcmalloc ../src
```

### 2. `heap dump` says "profiler not running"

You must call `start_profiler` first:
```bash
ceph tell osd.0 heap start_profiler
# wait...
ceph tell osd.0 heap dump
```

### 3. `heap stats` works but `dump` doesn't

`stats` uses `MallocExtension::GetStats()` — always available with TCMalloc.
`dump` uses `HeapProfilerDump()` — requires `HeapProfilerStart()` first.
These are separate features within gperftools.

### 4. Where are the `.heap` files?

Written to the log directory, named like:
```
/var/log/ceph/ceph-osd.0.profile.0001.heap
```
TCMalloc auto-increments the number on each dump.

### 5. `set_heap_property` returns `"invalid property"`

The property name must exactly match a TCMalloc property. Common ones:
```bash
# Read-only properties:
ceph tell osd.0 get_heap_property generic.current_allocated_bytes
ceph tell osd.0 get_heap_property generic.heap_size
ceph tell osd.0 get_heap_property tcmalloc.pageheap_free_bytes
ceph tell osd.0 get_heap_property tcmalloc.pageheap_unmapped_bytes

# Writable property:
ceph tell osd.0 set_heap_property tcmalloc.max_total_thread_cache_bytes 67108864
```

If you try to set a read-only property, you'll get `"invalid property"`.

### 6. Forgetting to install gperftools

```bash
# Ubuntu/Debian
sudo apt install libgoogle-perftools-dev google-perftools

# CentOS/RHEL
sudo yum install gperftools-devel gperftools
```

### 7. OSD vs MDS: `set_heap_property` is OSD-only

If you try `ceph tell mds.a set_heap_property ...`, the MDS will not recognize
the command. The `set_heap_property`/`get_heap_property` commands are only
registered by the OSD.

### 8. Forward declaration can be confusing

The `heap()` function has a forward declaration at line 2125 and its actual
implementation at line 11812. If you're searching for the implementation,
look at the **end** of `OSD.cc`, inside `namespace ceph::osd_cmds`.

---

## Summary of Files and Their Heap Profiling Roles

| File | Lines of interest | What it does for profiling |
|------|-------------------|---------------------------|
| `src/osd/CMakeLists.txt` | Line 69 | Links `heap_profiler` library into OSD |
| `src/osd/OSD.cc` | Line 133 | `#include "perfglue/heap_profiler.h"` |
| `src/osd/OSD.cc` | Lines 2122-2130 | Forward declaration of `ceph::osd_cmds::heap()` |
| `src/osd/OSD.cc` | Lines 2665-2689 | `OSDSocketHook` class (AdminSocket bridge) |
| `src/osd/OSD.cc` | Lines 2999-3022 | `set_heap_property` handler with `ceph_heap_set_numeric_property()` |
| `src/osd/OSD.cc` | Lines 3023-3041 | `get_heap_property` handler with `ceph_heap_get_numeric_property()` |
| `src/osd/OSD.cc` | Lines 3171-3175 | `heap` command dispatch to `ceph::osd_cmds::heap()` |
| `src/osd/OSD.cc` | Lines 4154-4165 | Registration of `set_heap_property` and `get_heap_property` |
| `src/osd/OSD.cc` | Lines 4388-4395 | Registration of `heap` command |
| `src/osd/OSD.cc` | Lines 11810-11841 | `ceph::osd_cmds::heap()` full implementation |
| `src/osd/OSD.h` | Line 1295 | Declares `OSDSocketHook *asok_hook` member |
