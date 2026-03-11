# MDS Heap Profiling — Deep-Dive, Line-by-Line Guide

> **Audience**: Complete beginner to Ceph internals, TCMalloc, and memory profiling.
> **Scope**: Only MDS-directory files (`src/mds/*`). Perfglue implementation details are summarised
> where needed but the focus is on the **MDS code that uses them**.

---

## Table of Contents

1. [Quick Orientation — How the Pieces Fit Together](#1-quick-orientation)
2. [File 1: `src/mds/CMakeLists.txt` — Linking the Profiler](#2-cmakeliststxt)
3. [File 2: `src/mds/MDSDaemon.h` — Class Skeleton](#3-mdsdaemonh)
4. [File 3: `src/mds/MDSDaemon.cc` — The Heart of Heap Command Handling](#4-mdsdaemoncc)
   - 4a. The `#include`
   - 4b. The `MDSSocketHook` Class
   - 4c. `asok_command()` — The Heap Handler
   - 4d. `set_up_admin_socket()` — Registering the "heap" Command
5. [File 4: `src/mds/MDSRank.h` — Heap Perf-Counter Enum](#5-mdsrankh)
6. [File 5: `src/mds/MDSRank.cc` — Creating the Heap Perf Counter](#6-mdsrankcc)
7. [File 6: `src/mds/MDCache.cc` — Periodic Memory Release & Heap Stats Logging](#7-mdcachecc)
   - 7a. The `#include`
   - 7b. `check_memory_usage()` — Logging Heap Size
   - 7c. `upkeep_main()` — The Background Thread That Releases Memory
8. [End-to-End Flow: `ceph tell mds.a heap dump`](#8-end-to-end-flow)
9. [End-to-End Flow: Periodic Memory Release](#9-periodic-release-flow)
10. [Glossary of `ceph_heap_*` Functions Used by MDS](#10-glossary)
11. [Common Pitfalls & Gotchas](#11-pitfalls)

---

<a id="1-quick-orientation"></a>
## 1. Quick Orientation — How the Pieces Fit Together

Before we dive into code, here is the 30-second mental model:

```
┌─────────────────────────────────────────────────────────────────┐
│  Operator types:  ceph tell mds.a heap dump                    │
│                          │                                      │
│                          ▼                                      │
│               AdminSocket (common library)                      │
│                          │                                      │
│                          ▼                                      │
│              MDSSocketHook.call_async()                         │
│                          │                                      │
│                          ▼                                      │
│      MDSDaemon::asok_command()   ◄── checks ceph_using_tcmalloc()│
│                          │                                      │
│                          ▼                                      │
│     ceph_heap_profiler_handle_command()    (in perfglue library) │
│                          │                                      │
│                          ▼                                      │
│           TCMalloc APIs (HeapProfilerDump, etc.)                │
└─────────────────────────────────────────────────────────────────┘
```

There is also a **background path**: the `MDCache` upkeep thread periodically calls
`ceph_heap_release_free_memory()` to return freed memory to the OS, and logs the
current heap size into perf counters.

> 📖 **Background — What is the AdminSocket?**
> Every Ceph daemon opens a Unix domain socket (usually at
> `/var/run/ceph/ceph-mds.a.asok`). The `ceph tell` CLI connects to this socket
> and sends a JSON command. The daemon's `AdminSocket` class receives it, looks up
> which "hook" is registered for that command name, and calls that hook. In the
> MDS, the hook is `MDSSocketHook`.

---

<a id="2-cmakeliststxt"></a>
## 2. File 1: `src/mds/CMakeLists.txt` — Linking the Profiler

**Full path**: `src/mds/CMakeLists.txt` (57 lines)

**Role**: This CMake file defines the `mds` static library — the compiled code that
becomes part of the `ceph-mds` binary. Critically, it links the `heap_profiler`
library into MDS.

### The full file

```cmake
set(mds_srcs
  BatchOp.cc
  Capability.cc
  MDSDaemon.cc
  MDSRank.cc
  Beacon.cc
  flock.cc
  locks.c
  journal.cc
  Server.cc
  Mutation.cc
  MDCache.cc
  RecoveryQueue.cc
  StrayManager.cc
  PurgeQueue.cc
  Locker.cc
  Migrator.cc
  MDBalancer.cc
  CDentry.cc
  CDir.cc
  CInode.cc
  LogEvent.cc
  MDSTable.cc
  InoTable.cc
  JournalPointer.cc
  MDSTableClient.cc
  MDSTableServer.cc
  ScrubStack.cc
  DamageTable.cc
  SimpleLock.cc
  SnapRealm.cc
  SnapServer.cc
  SnapClient.cc
  snap.cc
  SessionMap.cc
  MDSContext.cc
  MDLog.cc
  MDSCacheObject.cc
  Mantle.cc
  Anchor.cc
  OpenFileTable.cc
  MDSPinger.cc
  MetricAggregator.cc
  MetricsHandler.cc
  QuiesceDbManager.cc
  QuiesceAgent.cc
  MDSRankQuiesce.cc
  ${CMAKE_SOURCE_DIR}/src/common/TrackedOp.cc
  ${CMAKE_SOURCE_DIR}/src/common/MemoryModel.cc
  ${CMAKE_SOURCE_DIR}/src/osdc/Journaler.cc
  ${CMAKE_SOURCE_DIR}/src/mgr/MDSPerfMetricTypes.cc)
add_library(mds STATIC ${mds_srcs})
target_link_libraries(mds PRIVATE
  legacy-option-headers Boost::url
  heap_profiler cpu_profiler osdc ${LUA_LIBRARIES})
target_include_directories(mds PRIVATE "${LUA_INCLUDE_DIR}")
```

### Line-by-line explanation of the profiling-relevant parts

```cmake
add_library(mds STATIC ${mds_srcs})
```

**What it does**: Creates a static library called `mds` from all the `.cc` files
listed above. A static library (`.a` file) is a collection of compiled object
files that get merged into the final executable.

> 📖 **Background — Static vs Shared libraries**: A *static* library is embedded
> directly into the binary at link time. A *shared* library (`.so`) is loaded at
> runtime. Ceph builds most internal components as static libraries so everything
> gets baked into one `ceph-mds` binary.

```cmake
target_link_libraries(mds PRIVATE
  legacy-option-headers Boost::url
  heap_profiler cpu_profiler osdc ${LUA_LIBRARIES})
```

**What it does**: Tells the linker: "When you assemble the `mds` library, also
pull in these other libraries." The one we care about is **`heap_profiler`**.

**Why `heap_profiler` is here**: The `heap_profiler` library is defined in
`src/perfglue/CMakeLists.txt`. Depending on the build option `-DALLOCATOR=tcmalloc`,
it either contains the **real** TCMalloc wrapper (`heap_profiler.cc`) or a
**stub** (`disabled_heap_profiler.cc`). By linking it here, every `.cc` file
in the MDS that `#include`s `"perfglue/heap_profiler.h"` gets access to
`ceph_heap_profiler_handle_command()`, `ceph_heap_release_free_memory()`, etc.

**The chain**: `mds` links → `heap_profiler` links → `gperftools::tcmalloc`.
By the time the final `ceph-mds` binary is assembled, **TCMalloc replaces the
default `malloc`/`free`/`new`/`delete`** for the entire process.

> ⚠️ **Gotcha**: If you build Ceph with `-DALLOCATOR=libc` (the default on some
> platforms), the `heap_profiler` library will be the stub. All heap commands
> will return `"not using tcmalloc"`. Check your build flags!

---

<a id="3-mdsdaemonh"></a>
## 3. File 2: `src/mds/MDSDaemon.h` — Class Skeleton

**Full path**: `src/mds/MDSDaemon.h` (160 lines)

**Role**: Header file that declares the `MDSDaemon` class. MDSDaemon is the
**top-level process class** — it owns the event loop, the messenger (network),
the MonClient, and the AdminSocket hook. Think of it as the "main" object of
the ceph-mds process.

### Profiling-relevant declarations

```cpp
class MDSDaemon : public Dispatcher {
 public:
  MDSDaemon(std::string_view n, Messenger *m, MonClient *mc,
            boost::asio::io_context& ioctx);

  // ...

 protected:
  // admin socket handling
  friend class MDSSocketHook;                    // ◄── [1]

  void set_up_admin_socket();                    // ◄── [2]
  void clean_up_admin_socket();
  void asok_command(                             // ◄── [3]
    std::string_view command,
    const cmdmap_t& cmdmap,
    Formatter *f,
    const bufferlist &inbl,
    asok_finisher on_finish);

  // ...

  class MDSSocketHook *asok_hook = nullptr;      // ◄── [4]
};
```

Let's go through each marked line:

**[1] `friend class MDSSocketHook;`**

```cpp
  friend class MDSSocketHook;
```

This means `MDSSocketHook` (which is defined inside `MDSDaemon.cc`) is allowed
to access the private/protected members of `MDSDaemon`. The hook needs to call
`mds->asok_command(...)`, which is a `protected` method. Without `friend`, the
compiler would block that call.

> 📖 **Background — `friend` in C++**: A `friend` declaration grants another
> class or function unrestricted access to the private and protected members of
> the current class. It's a way of saying "I trust this class to poke at my
> internals."

**[2] `void set_up_admin_socket();`**

This is where the "heap" command (and all other admin commands like "status",
"dump cache", etc.) get registered with the AdminSocket. We'll see the full
implementation in Section 4d.

**[3] `void asok_command(...);`**

This is the **central dispatcher** method. When any admin command arrives over
the socket, it lands here. The method checks the command string and routes it
to the right handler. For `"heap"` commands, it routes to
`ceph_heap_profiler_handle_command()`. We'll dissect this in Section 4c.

**[4] `class MDSSocketHook *asok_hook = nullptr;`**

A pointer to the hook object that the AdminSocket framework calls. It's
initialized in `set_up_admin_socket()` and cleaned up in
`clean_up_admin_socket()`. Starts as `nullptr` and stays that way until `init()`
is called.

---

<a id="4-mdsdaemoncc"></a>
## 4. File 3: `src/mds/MDSDaemon.cc` — The Heart of Heap Command Handling

**Full path**: `src/mds/MDSDaemon.cc` (1285 lines)

**Role**: This is the **most important MDS file for heap profiling**. It contains:
- The `#include` of the heap profiler header
- The `MDSSocketHook` class that bridges AdminSocket → MDS
- The `asok_command()` method that processes `"heap"` commands
- The `set_up_admin_socket()` method that registers the `"heap"` command

---

<a id="4a-include"></a>
### 4a. The `#include` (line 72)

```cpp
#include "perfglue/heap_profiler.h"
```

**What it does**: Brings in the declarations of all `ceph_heap_*` functions:
- `ceph_using_tcmalloc()`
- `ceph_heap_profiler_handle_command()`
- `ceph_heap_release_free_memory()`
- etc.

**Why it exists**: Without this include, the compiler wouldn't know that
`ceph_heap_profiler_handle_command()` exists when we try to call it on line 216.

**Where is this file?** It lives at `src/perfglue/heap_profiler.h`. The header
declares a *uniform API* — the same function signatures regardless of whether
TCMalloc is actually linked. The *implementation* comes from either
`heap_profiler.cc` (real) or `disabled_heap_profiler.cc` (stub), selected at
build time.

> This is the only place in this file where heap profiling is "imported." Every
> other heap-related line in the file uses the functions this include provides.

---

<a id="4b-hook"></a>
### 4b. The `MDSSocketHook` Class (lines 128-149)

This small class is the bridge between the AdminSocket framework and the
MDSDaemon. Let's go through it line by line:

```cpp
class MDSSocketHook : public AdminSocketHook {
  MDSDaemon *mds;
public:
  explicit MDSSocketHook(MDSDaemon *m) : mds(m) {}
```

**Line by line:**

| Line | Code | Explanation |
|------|------|-------------|
| `class MDSSocketHook : public AdminSocketHook` | Inherits from AdminSocketHook. AdminSocketHook is the base class that the AdminSocket framework expects. Any class that wants to receive admin commands must inherit from it. |
| `MDSDaemon *mds;` | A raw pointer back to the `MDSDaemon` instance. We need this so that when a command arrives, we can call `mds->asok_command(...)`. |
| `explicit MDSSocketHook(MDSDaemon *m) : mds(m) {}` | Constructor. Stores the pointer to the owning MDSDaemon. `explicit` prevents accidental implicit conversions. |

```cpp
  int call(
    std::string_view command,
    const cmdmap_t& cmdmap,
    const bufferlist&,
    Formatter *f,
    std::ostream& errss,
    ceph::buffer::list& out) override {
    ceph_abort("should go to call_async");
  }
```

**What it does**: This is the **synchronous** callback. The MDS **never** uses
synchronous command handling — it always uses the async version below. If
someone tries to call the synchronous path, the daemon deliberately crashes
(`ceph_abort`) to flag the programming error.

**Why it exists**: `AdminSocketHook` has two virtual methods: `call()` (sync)
and `call_async()` (async). The MDS overrides both. The sync one is a dead end
because MDS command handling may need to wait for locks or I/O (e.g., cache
drop commands), so everything goes through the async path.

> 📖 **Background — Synchronous vs Asynchronous command handling**: In the
> sync model, the admin socket thread blocks until the handler returns. In the
> async model, the handler is given a callback (`on_finish`) that it invokes
> when it's done — possibly much later, from a different thread.

```cpp
  void call_async(
    std::string_view command,
    const cmdmap_t& cmdmap,
    Formatter *f,
    const bufferlist& inbl,
    asok_finisher on_finish) override {
    mds->asok_command(command, cmdmap, f, inbl, on_finish);
  }
```

**What it does**: This is the **async** callback. When the AdminSocket receives
a command (like `"heap"`), it calls this method. The method simply forwards
everything to `MDSDaemon::asok_command()`.

**Key parameters explained:**

| Parameter | Type | Purpose |
|-----------|------|---------|
| `command` | `string_view` | The command name, e.g. `"heap"` |
| `cmdmap` | `cmdmap_t` | A map of parsed arguments. For `heap dump`, this contains `{"heapcmd": "dump"}` |
| `f` | `Formatter*` | A JSON/XML formatter for structured output |
| `inbl` | `bufferlist&` | Input data (not used for heap commands) |
| `on_finish` | `asok_finisher` | A callback function to call when the response is ready. This is how the AdminSocket knows the command is done. |

---

<a id="4c-handler"></a>
### 4c. `asok_command()` — The Heap Handler (lines 151-241)

This method is the central command dispatcher for all admin socket commands.
We'll focus only on the heap-related section. Here is the full heap block
(lines 202-219):

```cpp
  } else if (command == "heap") {
    if (!ceph_using_tcmalloc()) {
      ss << "not using tcmalloc";
      r = -EOPNOTSUPP;
    } else {
      string heapcmd;
      cmd_getval(cmdmap, "heapcmd", heapcmd);
      vector<string> heapcmd_vec;
      get_str_vec(heapcmd, heapcmd_vec);
      string value;
      if (cmd_getval(cmdmap, "value", value)) {
	heapcmd_vec.push_back(value);
      }
      std::stringstream outss;
      ceph_heap_profiler_handle_command(heapcmd_vec, outss);
      outbl.append(outss);
      r = 0;
    }
```

Now let's go through this **line by line**:

---

```cpp
  } else if (command == "heap") {
```

**What it does**: Checks if the incoming command string is `"heap"`. This is
how the dispatcher routes to the right handler — it's a simple if/else-if
chain comparing the command name.

**Context**: Before this line, there are handlers for `"status"`, `"lockup"`,
`"exit"`, and `"respawn"`. After this block, there's a handler for `"cpu_profiler"`,
and a catch-all that forwards to `MDSRank::handle_asok_command()`.

---

```cpp
    if (!ceph_using_tcmalloc()) {
```

**What it does**: Calls `ceph_using_tcmalloc()`, which is defined in the perfglue
library. If the MDS was built **without** TCMalloc (`-DALLOCATOR=libc`), this
function returns `false` (from the stub in `disabled_heap_profiler.cc`). If it
was built **with** TCMalloc, it returns `true` (from `heap_profiler.cc`).

**Why this check is critical**: TCMalloc's profiling APIs (`HeapProfilerStart`,
`HeapProfilerDump`, etc.) only exist if TCMalloc is actually linked. If we tried
to call them without TCMalloc, the program would crash or produce garbage. This
check is the **first line of defense**.

> 📖 **Background — compile-time vs runtime check**: This is actually a
> *compile-time* decision baked into the binary. The `ceph_using_tcmalloc()`
> function body is either `return true;` or `return false;` depending on which
> `.cc` file was compiled. It looks like a runtime check, but the answer is
> hardcoded at build time.

---

```cpp
      ss << "not using tcmalloc";
      r = -EOPNOTSUPP;
```

**What it does**: If TCMalloc is not available, writes an error message into the
`ss` stringstream and sets the return code to `-EOPNOTSUPP` (Operation Not
Supported). The user will see:

```
Error EOPNOTSUPP: not using tcmalloc
```

**Why `-EOPNOTSUPP`**: This is a standard POSIX error code meaning "this
operation is not supported." It's semantically correct — the operation (heap
profiling) genuinely can't work without TCMalloc.

---

```cpp
    } else {
```

If TCMalloc IS available, we proceed to process the heap subcommand.

---

```cpp
      string heapcmd;
      cmd_getval(cmdmap, "heapcmd", heapcmd);
```

**What it does**: Extracts the `heapcmd` parameter from the parsed command map.
When the user types `ceph tell mds.a heap dump`, the AdminSocket parser
produces:

```json
{"prefix": "heap", "heapcmd": "dump"}
```

So `heapcmd` becomes `"dump"`. Other possible values: `"start_profiler"`,
`"stop_profiler"`, `"release"`, `"get_release_rate"`, `"set_release_rate"`,
`"stats"`.

**`cmd_getval`** is a Ceph utility function that safely extracts a value from a
`cmdmap_t` (which is just a `std::map<std::string, ...variant...>`). If the
key doesn't exist, `heapcmd` stays empty.

---

```cpp
      vector<string> heapcmd_vec;
      get_str_vec(heapcmd, heapcmd_vec);
```

**What it does**: Converts the `heapcmd` string into a vector of strings by
splitting on whitespace/commas. For a simple command like `"dump"`, this
produces a one-element vector: `["dump"]`.

**Why a vector?** The `ceph_heap_profiler_handle_command()` function expects a
`vector<string>`. This is a generalized interface that supports commands with
multiple words.

---

```cpp
      string value;
      if (cmd_getval(cmdmap, "value", value)) {
	heapcmd_vec.push_back(value);
      }
```

**What it does**: Checks if there's an optional `"value"` parameter. This is
used for the `"set_release_rate"` subcommand, which takes a numeric argument.
For example:

```bash
ceph tell mds.a heap set_release_rate 2.0
```

Here `cmdmap` would contain `{"heapcmd": "set_release_rate", "value": "2.0"}`.
The code appends `"2.0"` to the vector, producing `["set_release_rate", "2.0"]`.

For commands like `dump` or `stats` that don't take a value, `cmd_getval`
returns `false` and nothing is appended.

---

```cpp
      std::stringstream outss;
      ceph_heap_profiler_handle_command(heapcmd_vec, outss);
```

**What it does**: Creates an output stringstream and passes it along with the
command vector to `ceph_heap_profiler_handle_command()`. This function lives
in the perfglue library (`heap_profiler.cc`) and is the **dispatcher for all
heap subcommands**. It parses `heapcmd_vec[0]` to determine which subcommand
was requested, then calls the appropriate TCMalloc API.

Here's what happens inside that function for each subcommand:

| Subcommand | TCMalloc API called | What happens |
|---|---|---|
| `dump` | `IsHeapProfilerRunning()`, `MallocExtension::GetStats()`, `HeapProfilerDump()` | Checks if profiler is running, logs stats, writes a `.heap` file |
| `start_profiler` | `HeapProfilerStart()` | Begins profiling; constructs a filename like `/var/log/ceph/ceph-mds.a.profile` |
| `stop_profiler` | `HeapProfilerStop()` | Stops profiling |
| `release` | `MallocExtension::ReleaseFreeMemory()` | Returns free-listed memory to the OS |
| `get_release_rate` | `MallocExtension::GetMemoryReleaseRate()` | Returns how aggressively TCMalloc returns memory |
| `set_release_rate` | `MallocExtension::SetMemoryReleaseRate()` | Sets the release rate (takes a double from `heapcmd_vec[1]`) |
| `stats` | `MallocExtension::GetStats()` | Prints a human-readable TCMalloc stats summary |

**The output goes into `outss`** — this stringstream is how the tcmalloc
stats/messages get sent back to the operator.

---

```cpp
      outbl.append(outss);
      r = 0;
```

**What it does**: Appends the contents of `outss` (the profiler's text output)
to the `outbl` bufferlist. `outbl` is the response data that gets sent back
over the AdminSocket to the `ceph tell` CLI.

Sets `r = 0` to indicate success.

---

**After the if/else block ends (line 241):**

```cpp
  on_finish(r, ss.str(), outbl);
```

**What it does**: Calls the completion callback with:
- `r` — the numeric return code (0 for success, negative for error)
- `ss.str()` — the error message string (empty on success)
- `outbl` — the output data (the heap stats text, etc.)

This sends the response back to the `ceph tell` CLI over the AdminSocket.

---

<a id="4d-register"></a>
### 4d. `set_up_admin_socket()` — Registering the "heap" Command (lines 568-575)

This method is called once during `MDSDaemon::init()`. It registers all admin
commands with the AdminSocket. Here is the heap registration:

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

Let's break this down piece by piece:

---

```cpp
  r = admin_socket->register_command(
```

**What it does**: Calls the AdminSocket's `register_command` method. This tells
the AdminSocket: "When someone sends a command that starts with `heap`, call my
hook."

---

```cpp
    "heap " \
```

**What it does**: The command prefix. The AdminSocket uses this to match
incoming commands. When a user types `ceph tell mds.a heap dump`, the
AdminSocket sees that `"heap"` matches this registered command.

The backslash `\` at the end is a C++ string literal continuation — it
concatenates with the next line at compile time.

---

```cpp
    "name=heapcmd,type=CephChoices,strings="				\
    "dump|start_profiler|stop_profiler|release|get_release_rate|set_release_rate|stats " \
```

**What it does**: Defines the first parameter of the command using Ceph's
command description language:

| Part | Meaning |
|------|---------|
| `name=heapcmd` | The parameter is called `heapcmd` (this is the key used in `cmd_getval(cmdmap, "heapcmd", heapcmd)` in the handler) |
| `type=CephChoices` | The parameter must be one of a fixed set of choices |
| `strings=dump|start_profiler|...` | The valid choices, separated by `|` |

This means the AdminSocket will **reject** invalid subcommands before they even
reach `asok_command()`. If a user types `ceph tell mds.a heap invalid`, the
AdminSocket responds with an error immediately.

---

```cpp
    "name=value,type=CephString,req=false",
```

**What it does**: Defines an optional second parameter called `value`. This is
for `set_release_rate`, which needs a number:

```bash
ceph tell mds.a heap set_release_rate 2.0
```

`req=false` means this parameter is optional. Most heap subcommands don't
need it.

---

```cpp
    asok_hook,
```

**What it does**: Passes the `MDSSocketHook` instance as the handler. When the
AdminSocket receives a matching command, it calls `asok_hook->call_async(...)`,
which forwards to `MDSDaemon::asok_command()`.

---

```cpp
    "show heap usage info (available only if compiled with tcmalloc)");
```

**What it does**: The help text for the command. This shows up when you run
`ceph tell mds.a help`. Note the explicit warning about TCMalloc — the
developers are telling operators upfront that this feature requires a specific
build configuration.

---

```cpp
  ceph_assert(r == 0);
```

**What it does**: Asserts that registration succeeded. `register_command`
returns 0 on success. If it returned non-zero (e.g., a command with the same
name was already registered), the MDS would crash immediately during startup.
This is a design-time safety check — it catches programming errors, not
runtime issues.

---

<a id="5-mdsrankh"></a>
## 5. File 4: `src/mds/MDSRank.h` — Heap Perf-Counter Enum

**Full path**: `src/mds/MDSRank.h` (728 lines)

**Role**: Declares the `MDSRank` class and its associated enums. The part
relevant to heap profiling is the **memory utilization perf counter enum**.

### The relevant enum (lines 110-128)

```cpp
// memory utilization
enum {
  l_mdm_first = 2500,
  l_mdm_ino,
  l_mdm_inoa,
  l_mdm_inos,
  l_mdm_dir,
  l_mdm_dira,
  l_mdm_dirs,
  l_mdm_dn,
  l_mdm_dna,
  l_mdm_dns,
  l_mdm_cap,
  l_mdm_capa,
  l_mdm_caps,
  l_mdm_rss,
  l_mdm_heap,      // ◄── THIS IS THE ONE
  l_mdm_last,
};
```

**Line-by-line:**

| Enum Value | Meaning |
|---|---|
| `l_mdm_first = 2500` | Starting sentinel value. Tells the perf counter system where this group begins. The number 2500 is arbitrary but must not overlap with other counter groups. |
| `l_mdm_ino` | Count of inodes currently in memory |
| `l_mdm_inoa` | Count of inodes *opened* (counter, goes up) |
| `l_mdm_inos` | Count of inodes *closed* (counter, goes up) |
| `l_mdm_dir` | Count of directories in memory |
| `l_mdm_dira` / `l_mdm_dirs` | Directories opened/closed |
| `l_mdm_dn` / `l_mdm_dna` / `l_mdm_dns` | Dentries and opened/closed counts |
| `l_mdm_cap` / `l_mdm_capa` / `l_mdm_caps` | Capabilities and added/removed counts |
| `l_mdm_rss` | RSS (Resident Set Size) — total physical memory used by the process |
| **`l_mdm_heap`** | **Heap size as reported by TCMalloc or the memory model.** This is the perf counter that gets set in `MDCache::check_memory_usage()`. |
| `l_mdm_last` | Ending sentinel. The perf counter system uses `first` and `last` to know the range. |

> 📖 **Background — Perf counters**: Ceph's perf counter system lets every
> daemon export numeric metrics. You can view them with
> `ceph daemon mds.a perf dump`. Each counter has an enum ID (like `l_mdm_heap`)
> and a string name (like `"heap"`). The enum provides type-safe, fast access
> in C++ code.

---

<a id="6-mdsrankcc"></a>
## 6. File 5: `src/mds/MDSRank.cc` — Creating the Heap Perf Counter

**Full path**: `src/mds/MDSRank.cc` (4352 lines)

**Role**: Implements `MDSRank`, which represents a specific MDS rank
(e.g., rank 0 in a filesystem). The profiling-relevant section is in
`create_logger()`.

### `create_logger()` — Heap counter (line 3838)

```cpp
void MDSRank::create_logger()
{
  // ... (mds_plb block for "mds" counters omitted for brevity) ...

  {
    PerfCountersBuilder mdm_plb(g_ceph_context, "mds_mem", l_mdm_first, l_mdm_last);
```

**What it does**: Creates a PerfCountersBuilder for the `"mds_mem"` counter
group. The builder collects counter definitions and then creates the actual
counter object.

| Parameter | Value | Meaning |
|---|---|---|
| `g_ceph_context` | global | The CephContext singleton — needed for registration |
| `"mds_mem"` | string | The prefix for all counters in this group. When you run `ceph daemon mds.a perf dump`, you'll see a `"mds_mem"` section |
| `l_mdm_first` | 2500 | Start of the enum range |
| `l_mdm_last` | 2514 (approx) | End of the enum range |

```cpp
    // ... other counters ...

    mdm_plb.add_u64(l_mdm_rss, "rss", "RSS", "rss",
                    PerfCountersBuilder::PRIO_USEFUL);
```

RSS counter — we'll see this set alongside heap.

```cpp
    mdm_plb.add_u64(l_mdm_heap, "heap", "Heap size");
```

**What it does**: Registers the `l_mdm_heap` counter with string name `"heap"`
and description `"Heap size"`. This is a gauge-type counter (current value,
not cumulative).

**Why no priority?** It inherits the default priority set two lines above:
`PerfCountersBuilder::PRIO_USEFUL`. This means it shows up in normal perf
dumps but not in the "critical" short view.

```cpp
    mlogger = mdm_plb.create_perf_counters();
    g_ceph_context->get_perfcounters_collection()->add(mlogger);
  }
```

**What it does**: Finalizes the counter object and registers it with the global
collection. After this, `mds->mlogger->set(l_mdm_heap, value)` will update the
counter, and `ceph daemon mds.a perf dump` will show its current value.

---

<a id="7-mdcachecc"></a>
## 7. File 6: `src/mds/MDCache.cc` — Periodic Memory Release & Heap Stats Logging

**Full path**: `src/mds/MDCache.cc` (15031 lines)

**Role**: `MDCache` manages the MDS's in-memory metadata cache (inodes,
dentries, directories). It's the largest file in the MDS. For heap profiling,
it does two things:

1. **Logs heap size** into perf counters periodically
2. **Releases free memory** back to the OS periodically

---

<a id="7a-include"></a>
### 7a. The `#include` (line 106)

```cpp
#include "perfglue/heap_profiler.h"
```

Same as MDSDaemon.cc — this include makes `ceph_heap_release_free_memory()`
available.

---

<a id="7b-memory"></a>
### 7b. `check_memory_usage()` — Logging Heap Size (lines 8060-8086)

This method is called from the upkeep thread to sample and log memory usage.
Here is the profiling-relevant section:

```cpp
  if (upkeep_memory_stats) {
    auto maybe_memory_snap = upkeep_memory_stats->full_sample();
    if (maybe_memory_snap) {
      memory_snap = *maybe_memory_snap;
    }
  }
```

**What it does**: Takes a "memory snapshot" by reading `/proc/self/status`
and `/proc/self/statm` on Linux. This gives us RSS, heap size, total VM, etc.
The `MemoryModel` class handles the file parsing.

> 📖 **Background — `/proc/self/status`**: On Linux, every process has a
> special directory `/proc/<pid>/` with files that expose OS-level stats.
> `/proc/self/` is a symlink to the current process's `/proc/<pid>/`.
> `status` contains VmSize, VmRSS, VmData (heap approximation), etc.

```cpp
  dout(2) << "Memory usage: "
	   << " total " << memory_snap.get_total()
	   << ", rss " << memory_snap.get_rss()
	   << ", heap " << memory_snap.get_heap()
	   << ", baseline " << upkeep_mem_baseline.get_heap()
	   << ", " << num_inodes_with_caps << " / " << CInode::count() << " inodes have caps"
	   << ", " << Capability::count() << " caps, " << caps_per_inode << " caps per inode"
	   << dendl;
```

**What it does**: Logs a debug message (at level 2) showing:
- **total**: Total virtual memory size
- **rss**: Physical memory (Resident Set Size)
- **heap**: Heap size (the data segment, which approximates heap usage)
- **baseline**: The heap size when the upkeep thread first started (for comparison)
- Inode and capability counts (not directly profiling-related but useful context)

This log line is your primary diagnostic tool when investigating MDS memory usage.
You'll see it in the MDS log file (e.g., `/var/log/ceph/ceph-mds.a.log`) if
debug level ≥ 2.

**Example log output:**
```
2024-01-15 10:30:45.123 mds.0.cache Memory usage:  total 2147483648, rss 1073741824, heap 536870912, baseline 134217728, 50000 / 100000 inodes have caps, 75000 caps, 0.75 caps per inode
```

```cpp
  mds->mlogger->set(l_mdm_rss, memory_snap.get_rss());
  mds->mlogger->set(l_mdm_heap, memory_snap.get_heap());
```

**What it does**: Updates the perf counters that we registered in
`MDSRank::create_logger()`. After this call:
- `ceph daemon mds.a perf dump mds_mem` will show the current `rss` and `heap` values
- Ceph's telemetry/mgr modules can scrape these values for dashboards

**The `mlogger` pointer** points to the `PerfCounters` object we created in
Section 6. `l_mdm_heap` is the enum value from Section 5.

> **Note**: `memory_snap.get_heap()` comes from `MemoryModel`, **not** from
> TCMalloc's `MallocExtension::GetStats()`. It reads the Linux `/proc` files.
> This works even without TCMalloc — it's an OS-level measurement. The
> TCMalloc-specific stats are only available through the `heap stats` admin
> command.

---

<a id="7c-upkeep"></a>
### 7c. `upkeep_main()` — The Background Thread That Releases Memory (lines 14758-14831)

This is a **dedicated background thread** that runs for the entire lifetime of
the MDS. It does cache trimming, memory checking, and — most relevant to us —
periodic memory release. Let's trace the heap-relevant parts:

```cpp
void MDCache::upkeep_main(void)
{
  ceph_pthread_setname("mds-cache-trim");
  std::unique_lock lock(upkeep_mutex);
```

**What it does**: Sets the thread name to `"mds-cache-trim"` (visible in `top -H`
or `ps -eLf`). Acquires the upkeep mutex — this thread has its own lock, separate
from the main `mds_lock`.

```cpp
  while (!upkeep_trim_shutdown.load()) {
```

**What it does**: The main loop. Keeps running until `upkeep_trim_shutdown` is
set to `true` (which happens during MDS shutdown).

```cpp
    // ... (cache trimming section — not profiling-related) ...

    since = now-upkeep_last_release;
    auto release_interval = clock::duration(g_conf().get_val<std::chrono::seconds>("mds_cache_release_free_interval"));
```

**What it does**: Calculates how long it's been since the last memory release
and reads the configured release interval from the config option
`mds_cache_release_free_interval`.

**Default value**: 10 seconds (check with `ceph config show mds.a`).

This means: **every 10 seconds** (by default), the MDS gives freed memory back
to the OS.

```cpp
    if (since >= release_interval*.90) {
```

**What it does**: Checks if 90% of the interval has elapsed. The `.90` factor
adds some tolerance — it triggers slightly early to avoid drift. If the
interval is 10 seconds, this fires at ~9 seconds.

```cpp
      /* XXX not necessary once MDCache uses PriorityCache */
      dout(10) << "releasing free memory" << dendl;
      ceph_heap_release_free_memory();
```

**What it does**: This is the **critical line**. It calls
`ceph_heap_release_free_memory()`, which calls
`MallocExtension::instance()->ReleaseFreeMemory()` inside the perfglue library.

**What `ReleaseFreeMemory` does in TCMalloc**: TCMalloc keeps freed memory in
internal caches (per-thread caches, central free lists, page heaps) for reuse.
`ReleaseFreeMemory()` walks through all these caches and calls
`madvise(MADV_DONTNEED)` on the underlying pages, telling the OS: "I don't
need this memory right now, you can reclaim the physical pages."

> 📖 **Background — `madvise(MADV_DONTNEED)`**: This Linux system call tells the
> kernel that a range of memory pages isn't needed. The kernel can then reclaim
> the physical RAM (but keeps the virtual address range valid). If the program
> later touches those pages, the kernel will silently provide zero-filled pages.
> **This is different from `free()`** — `free()` returns memory to the
> allocator's free list; `madvise` returns the physical pages to the OS.

**Why this matters for MDS**: The MDS allocates and frees metadata objects
(inodes, dentries, etc.) constantly. Without periodic release, TCMalloc would
hold onto freed pages indefinitely, and the MDS process would appear to use
more and more RSS even though most of it is actually free. This periodic call
keeps RSS from bloating.

> The `/* XXX */` comment hints that this is a workaround. In the future, the
> MDS may use `PriorityCache` (a more sophisticated memory management system
> used by the OSD), which handles release automatically.

```cpp
      upkeep_last_release = clock::now();
    } else {
      release_interval -= since;
    }
```

**What it does**: Records when the release happened (so the next iteration can
calculate `since` correctly). If the interval hasn't elapsed yet, adjusts the
remaining wait time.

```cpp
    auto interval = std::min(release_interval, trim_interval);
    dout(20) << "upkeep thread waiting interval " << interval << dendl;
    upkeep_cvar.wait_for(lock, interval);
```

**What it does**: Sleeps for whichever interval is shorter (trim or release),
then loops back. The `wait_for` can also be woken early by
`upkeep_cvar.notify_one()` (e.g., during shutdown).

---

<a id="8-end-to-end-flow"></a>
## 8. End-to-End Flow: `ceph tell mds.a heap dump`

Here is the complete journey of a `heap dump` command through the MDS code:

```mermaid
sequenceDiagram
    participant Op as Operator (CLI)
    participant Mon as ceph-mon
    participant Asok as AdminSocket (Unix socket)
    participant Hook as MDSSocketHook
    participant Daemon as MDSDaemon::asok_command()
    participant PG as ceph_heap_profiler_handle_command()
    participant TC as TCMalloc APIs
    participant Disk as Filesystem

    Op->>Mon: ceph tell mds.a heap dump
    Mon->>Asok: Forward command JSON via Unix socket
    Asok->>Hook: call_async("heap", {heapcmd:"dump"}, ...)
    Hook->>Daemon: mds->asok_command("heap", cmdmap, ...)

    Daemon->>Daemon: ceph_using_tcmalloc() → true ✓
    Daemon->>Daemon: cmd_getval → heapcmd = "dump"
    Daemon->>Daemon: Build heapcmd_vec = ["dump"]
    Daemon->>PG: ceph_heap_profiler_handle_command(["dump"], outss)

    PG->>TC: IsHeapProfilerRunning()
    TC-->>PG: true
    PG->>TC: MallocExtension::GetStats(buf, sizeof(buf))
    TC-->>PG: (fills buf with stats text)
    PG->>PG: Write stats to outss
    PG->>TC: HeapProfilerDump("admin request")
    TC->>Disk: Write .heap file to profile path
    TC-->>PG: (returns)

    PG-->>Daemon: outss now contains stats
    Daemon->>Daemon: outbl.append(outss)
    Daemon->>Asok: on_finish(0, "", outbl)
    Asok->>Op: Response with stats text
```

### Summary in plain English

1. **Operator** runs `ceph tell mds.a heap dump` on the CLI.
2. **ceph-mon** relays this to the MDS daemon via its admin socket.
3. The MDS **AdminSocket** receives the JSON command, finds that `"heap"` is
   registered, and calls `MDSSocketHook::call_async()`.
4. The hook calls `MDSDaemon::asok_command()`.
5. The method checks `ceph_using_tcmalloc()` → we're good.
6. It extracts `heapcmd = "dump"` from the command map.
7. It calls `ceph_heap_profiler_handle_command(["dump"], outss)`.
8. Inside the perfglue function:
   - Checks if the profiler is running
   - Gets TCMalloc stats text
   - Calls `HeapProfilerDump("admin request")` to write a `.heap` file
9. The stats text is sent back to the operator.
10. A `.heap` file is written to disk (e.g., `/var/log/ceph/ceph-mds.a.profile.0001.heap`).

---

<a id="9-periodic-release-flow"></a>
## 9. End-to-End Flow: Periodic Memory Release

```
┌─────────────────────────────────────────────────────────────┐
│              MDCache::upkeep_main()                         │
│              (background thread: "mds-cache-trim")          │
│                                                             │
│  every mds_cache_release_free_interval seconds (default 10):│
│                                                             │
│    1. check_memory_usage()                                  │
│       └─→ read /proc/self/status                            │
│       └─→ mlogger->set(l_mdm_heap, heap_bytes)              │
│       └─→ mlogger->set(l_mdm_rss, rss_bytes)                │
│                                                             │
│    2. ceph_heap_release_free_memory()                       │
│       └─→ MallocExtension::ReleaseFreeMemory()              │
│           └─→ madvise(MADV_DONTNEED) on free pages           │
│           └─→ RSS shrinks; freed pages returned to OS        │
└─────────────────────────────────────────────────────────────┘
```

---

<a id="10-glossary"></a>
## 10. Glossary of `ceph_heap_*` Functions Used by MDS

These are all the perfglue wrapper functions that the MDS code directly calls.
Each one maps to a TCMalloc API.

### `ceph_using_tcmalloc()`

```cpp
bool ceph_using_tcmalloc();
```

| Aspect | Detail |
|---|---|
| Called by | `MDSDaemon::asok_command()` (line 203) |
| Returns | `true` if TCMalloc is linked, `false` otherwise |
| TCMalloc API | None — this is a compile-time constant |
| MDS uses return value to | Guard all heap command processing. If `false`, returns error immediately. |

### `ceph_heap_profiler_handle_command()`

```cpp
void ceph_heap_profiler_handle_command(const std::vector<std::string> &cmd,
                                       std::ostream &out);
```

| Aspect | Detail |
|---|---|
| Called by | `MDSDaemon::asok_command()` (line 216) |
| Parameters | `cmd`: vector like `["dump"]` or `["set_release_rate", "2.0"]`; `out`: where output text goes |
| TCMalloc APIs | Depends on cmd[0]: `HeapProfilerStart()`, `HeapProfilerStop()`, `HeapProfilerDump()`, `IsHeapProfilerRunning()`, `MallocExtension::GetStats()`, `MallocExtension::ReleaseFreeMemory()`, `MallocExtension::GetMemoryReleaseRate()`, `MallocExtension::SetMemoryReleaseRate()` |
| MDS uses return value | The output stream `out` is appended to the AdminSocket response |

### `ceph_heap_release_free_memory()`

```cpp
void ceph_heap_release_free_memory();
```

| Aspect | Detail |
|---|---|
| Called by | `MDCache::upkeep_main()` (line 14822) |
| TCMalloc API | `MallocExtension::instance()->ReleaseFreeMemory()` |
| Effect | Returns cached free pages to the OS via `madvise(MADV_DONTNEED)`. Reduces RSS without affecting in-use memory. |
| Frequency | Every `mds_cache_release_free_interval` seconds (default: 10) |

---

<a id="11-pitfalls"></a>
## 11. Common Pitfalls & Gotchas

### 1. "not using tcmalloc"

**Symptom**: Every `ceph tell mds.a heap ...` command returns:
```
Error EOPNOTSUPP: not using tcmalloc
```

**Cause**: Ceph was built without TCMalloc. Check:
```bash
cmake ../src -DALLOCATOR=tcmalloc
```
Or check an existing build:
```bash
ceph tell mds.a heap stats
# If it works, TCMalloc is linked. If it says "not using tcmalloc", it's not.
```

### 2. `heap dump` returns "profiler not running"

**Symptom**: `ceph tell mds.a heap dump` says the profiler is not running.

**Cause**: You need to start the profiler first:
```bash
ceph tell mds.a heap start_profiler
ceph tell mds.a heap dump
```

The profiler is **not started by default**. `dump` only works after `start_profiler`.

### 3. Where are the `.heap` files?

The profile files are written to the path configured by `log_file` (or the
default log directory), with a name like:

```
/var/log/ceph/ceph-mds.<id>.profile.0001.heap
/var/log/ceph/ceph-mds.<id>.profile.0002.heap
```

TCMalloc auto-increments the number on each dump.

### 4. Forgetting to install google-perftools / gperftools

If you're building Ceph from source and want heap profiling:

```bash
# Ubuntu/Debian
sudo apt install libgoogle-perftools-dev google-perftools

# CentOS/RHEL
sudo yum install gperftools-devel gperftools
```

Then rebuild with `-DALLOCATOR=tcmalloc`.

### 5. `heap stats` works but `heap dump` doesn't

`stats` uses `MallocExtension::GetStats()` which **does not require the
heap profiler to be running**. It always works with TCMalloc.

`dump` uses `HeapProfilerDump()` which **requires** `HeapProfilerStart()` to
have been called first. These are separate features within gperftools.

### 6. High RSS despite low cache usage

If the MDS RSS keeps growing but the metadata cache is small, the periodic
`ceph_heap_release_free_memory()` should help. If it doesn't:

- Check `mds_cache_release_free_interval` — lower it (e.g., to 5 seconds)
- Manually release: `ceph tell mds.a heap release`
- Profile: `ceph tell mds.a heap start_profiler`, wait, then
  `ceph tell mds.a heap dump`, and analyze with `google-pprof`

### 7. The upkeep thread and the mds_lock

The `upkeep_main()` thread uses its own `upkeep_mutex`. When it needs to call
`check_memory_usage()` (which accesses MDS state), it **drops the upkeep_mutex
and acquires mds_lock** (line 14788-14790). This lock ordering prevents
deadlocks but means memory checks can be briefly delayed if the main MDS thread
is busy.

### 8. `l_mdm_heap` comes from `/proc`, not TCMalloc

A subtle point: the `l_mdm_heap` perf counter (visible in `perf dump`) gets its
value from `MemoryModel::get_heap()`, which reads Linux's `/proc/self/status`.
This is the **VmData** field, which approximates heap usage. It is **not** the
same as TCMalloc's internal accounting. The difference is usually small, but
TCMalloc may have additional overhead (internal structures, page alignment waste)
that doesn't show up in VmData.

---

## Summary of Files and Their Heap Profiling Roles

| File | Lines of interest | What it does for profiling |
|------|-------------------|---------------------------|
| `src/mds/CMakeLists.txt` | Line 55 | Links `heap_profiler` library into MDS |
| `src/mds/MDSDaemon.h` | Lines 86, 94-102, 143 | Declares `asok_command()`, AdminSocket hook, and `friend MDSSocketHook` |
| `src/mds/MDSDaemon.cc` | Line 72, Lines 128-149, Lines 202-219, Lines 568-575 | Includes profiler header, defines `MDSSocketHook`, handles `"heap"` commands, registers `"heap"` admin command |
| `src/mds/MDSRank.h` | Lines 110-128 | Defines `l_mdm_heap` perf counter enum |
| `src/mds/MDSRank.cc` | Line 3838 | Creates and registers the `l_mdm_heap` perf counter |
| `src/mds/MDCache.cc` | Line 106, Lines 8060-8086, Lines 14817-14823 | Includes profiler header, logs heap size to perf counters, periodically releases free memory |
