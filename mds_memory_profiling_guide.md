# MDS Memory Profiling Guide

> **Audience**: Junior engineers encountering Ceph MDS internals for the first time.
> **Scope** : Only the code paths directly related to memory profiling.
> **Ceph source tree root** : `src/` (all paths below are relative to this root unless stated otherwise).

---

## 1. Overview

### What is memory profiling?

Memory profiling is the practice of **measuring how a program allocates, uses, and releases memory** while it is running.
Think of it like a fitness tracker for your program's RAM:

* How much memory is in use right now?
* Which functions allocated the most?
* Is memory being freed back to the operating system, or is the process hoarding it?

Without profiling you can only see the *total* RSS (Resident Set Size) from `top` or `ps` — but you have no idea *where* inside the program that memory lives.

### Why does it matter for MDS?

The MDS (Metadata Server) maintains an **in-memory cache** of the entire directory tree it is responsible for.
A single MDS can hold millions of inodes, directory entries, and capabilities in memory.
If memory usage grows unexpectedly, the MDS may get OOM-killed by the kernel, which triggers a failover and disrupts client I/O.
Memory profiling lets you:

1. **Detect leaks** — memory that is allocated but never freed.
2. **Understand the cache footprint** — which subsystem (e.g., inodes vs. capabilities) dominates.
3. **Tune release behaviour** — tell the allocator to give memory back to the OS faster.

### What is TCMalloc?

**TCMalloc** (Thread-Caching Malloc) is a high-performance memory allocator developed by Google as part of the **gperftools** package.
It replaces the standard C library `malloc` / `free` / `new` / `delete` at **link time** — no source-code changes to allocation call sites are needed.

TCMalloc provides two major advantages over glibc's default allocator:

| Feature | glibc `ptmalloc2` | TCMalloc |
|---|---|---|
| Per-thread caching | No | Yes — each thread has a local free-list, reducing lock contention |
| Built-in heap profiler | No | Yes — can snapshot every allocation and produce `.heap` profile files |

> 📖 **Background – Heap free-list**: When you call `free()`, the memory is not immediately returned to the operating system. Instead it is placed on a **free-list** — a linked list of reusable memory chunks. The next `malloc()` of a similar size can grab a chunk from this list instantly, avoiding an expensive `brk` / `mmap` system call. TCMalloc maintains *per-thread* free-lists, which dramatically reduces locking.

---

## 2. File-by-File Breakdown

Below is every source file that touches memory profiling, in the order a request flows through them.

---

### 2.1 `src/perfglue/CMakeLists.txt` — Build-system TCMalloc integration

**Role**: This CMake file decides *which* implementation of the `heap_profiler` static library gets built. It is the single point that controls whether TCMalloc profiling is available at all.

```cmake
if(ALLOCATOR STREQUAL "tcmalloc")
  add_library(heap_profiler STATIC
    heap_profiler.cc)
  target_link_libraries(heap_profiler
    gperftools::tcmalloc)
else()
  add_library(heap_profiler STATIC
    disabled_heap_profiler.cc)
endif()
```

**Line-by-line explanation:**

| Line | Meaning |
|---|---|
| `if(ALLOCATOR STREQUAL "tcmalloc")` | Checks the CMake variable `ALLOCATOR`. This variable is set at the top-level `cmake` invocation (e.g., `-DALLOCATOR=tcmalloc`). |
| `add_library(heap_profiler STATIC heap_profiler.cc)` | If TCMalloc is selected, build the **real** profiler wrapper from `heap_profiler.cc`. |
| `target_link_libraries(heap_profiler gperftools::tcmalloc)` | Link the gperftools TCMalloc shared library (`libtcmalloc.so`) into this static library. This is how TCMalloc *replaces* the default allocator: at link time, all calls to `malloc`/`free`/`new`/`delete` resolve to TCMalloc's implementations. |
| `else()` … `disabled_heap_profiler.cc` | If a different allocator is selected, build a **stub** library where every profiling function is a harmless no-op. This lets the rest of the code compile and link without `#ifdef` spaghetti. |

**Design decision**: The Ceph developers chose a **compile-time strategy pattern** — two `.cc` files that implement the same header (`heap_profiler.h`) but with completely different bodies. This keeps the consuming code (MDS, OSD, MON) clean: they always call `ceph_heap_profiler_start()` etc., and the linker picks the right implementation.

---

### 2.2 `src/mds/CMakeLists.txt` — MDS library linkage

**Role**: Declares the `mds` static library and links it to the `heap_profiler` library defined above.

```cmake
add_library(mds STATIC ${mds_srcs})
target_link_libraries(mds PRIVATE
  legacy-option-headers Boost::url
  heap_profiler cpu_profiler osdc ${LUA_LIBRARIES})
```

**Key line:**

```cmake
  heap_profiler cpu_profiler osdc ${LUA_LIBRARIES})
```

This links `heap_profiler` (and `cpu_profiler`) into the `mds` static library. Because `heap_profiler` itself links `gperftools::tcmalloc`, the final `ceph-mds` binary will have TCMalloc as its allocator.

> If you ever see "not using tcmalloc" when you run a heap command, it means the build used `disabled_heap_profiler.cc` instead — check your `-DALLOCATOR=` flag.

---

### 2.3 `src/perfglue/heap_profiler.h` — The profiling API header

**Role**: Declares the **Ceph-internal wrapper API** that all daemons (MDS, OSD, MON) use to interact with TCMalloc. No daemon should ever call TCMalloc/gperftools functions directly.

```cpp
#ifndef HEAP_PROFILER_H_
#define HEAP_PROFILER_H_

#include <string>
#include <vector>
#include "common/config.h"

class LogClient;

/*
 * Ceph glue for the Google perftools heap profiler, included
 * as part of tcmalloc. This replaces ugly function pointers
 * and #ifdef hacks!
 */
bool ceph_using_tcmalloc();

void ceph_heap_profiler_init();

void ceph_heap_profiler_stats(char *buf, int length);

void ceph_heap_release_free_memory();

double ceph_heap_get_release_rate();

void ceph_heap_get_release_rate(double value);

bool ceph_heap_profiler_running();

void ceph_heap_profiler_start();

void ceph_heap_profiler_stop();

void ceph_heap_profiler_dump(const char *reason);

bool ceph_heap_get_numeric_property(const char *property, size_t *value);

bool ceph_heap_set_numeric_property(const char *property, size_t value);

void ceph_heap_profiler_handle_command(const std::vector<std::string> &cmd,
                                       std::ostream& out);

#endif /* HEAP_PROFILER_H_ */
```

**Function-by-function summary:**

| Function | Purpose |
|---|---|
| `ceph_using_tcmalloc()` | Returns `true` if TCMalloc is the active allocator. The MDS checks this before processing any heap command. |
| `ceph_heap_profiler_init()` | Called once at daemon startup. If the environment variable `CEPH_HEAP_PROFILER_INIT` is set, starts profiling automatically. |
| `ceph_heap_profiler_stats()` | Fills a buffer with a human-readable summary of TCMalloc internal state (current/peak heap, free-list sizes, etc.). |
| `ceph_heap_release_free_memory()` | Tells TCMalloc to return free-listed memory back to the OS. Used by the MDS upkeep thread on a periodic schedule. |
| `ceph_heap_get_release_rate()` | Gets TCMalloc's `memory_release_rate` — how aggressively it gives memory back. |
| `ceph_heap_set_release_rate()` | Sets the release rate (overloaded name in header — note this is `void` version taking `double`). |
| `ceph_heap_profiler_running()` | Returns whether the heap profiler is currently active (started and not stopped). |
| `ceph_heap_profiler_start()` | Begins heap profiling. Constructs a profile filename and calls `HeapProfilerStart()`. |
| `ceph_heap_profiler_stop()` | Stops heap profiling. |
| `ceph_heap_profiler_dump()` | Writes a `.heap` snapshot file to disk *right now*. |
| `ceph_heap_get_numeric_property()` | Gets arbitrary TCMalloc properties (e.g., `generic.current_allocated_bytes`). |
| `ceph_heap_set_numeric_property()` | Sets arbitrary TCMalloc properties. |
| `ceph_heap_profiler_handle_command()` | **The main entry point** called by MDS (and other daemons) to process subcommands like `dump`, `start_profiler`, etc. |

**Design decision**: The header acts as an **anti-corruption layer** between Ceph code and gperftools headers. If gperftools ever changes its API, only `heap_profiler.cc` needs to be updated.

---

### 2.4 `src/perfglue/heap_profiler.cc` — The real TCMalloc implementation

**Role**: Contains the actual calls to gperftools/TCMalloc APIs. This file is only compiled when `ALLOCATOR=tcmalloc`.

#### Includes

```cpp
#include "heap_profiler.h"
#include "acconfig.h"

#include <gperftools/heap-profiler.h>
#include <gperftools/malloc_extension.h>

#include "common/environment.h"
#include "common/LogClient.h"
#include "global/global_context.h"
#include "common/debug.h"

#include <iomanip>
```

* `<gperftools/heap-profiler.h>` — provides `HeapProfilerStart()`, `HeapProfilerStop()`, `HeapProfilerDump()`, `IsHeapProfilerRunning()`.
* `<gperftools/malloc_extension.h>` — provides `MallocExtension::instance()` which gives access to TCMalloc's statistics and control knobs.
* `"common/environment.h"` — for `get_env_bool()`, used to check the `CEPH_HEAP_PROFILER_INIT` environment variable.

#### `ceph_using_tcmalloc()`

```cpp
bool ceph_using_tcmalloc()
{
  return true;
}
```

When this file is compiled (TCMalloc build), we **always** return `true`. The disabled version returns `false`. This is how the MDS knows at runtime whether profiling is available.

#### `ceph_heap_profiler_init()`

```cpp
void ceph_heap_profiler_init()
{
  // Two other interesting environment variables to set are:
  // HEAP_PROFILE_ALLOCATION_INTERVAL, HEAP_PROFILE_INUSE_INTERVAL
  if (get_env_bool("CEPH_HEAP_PROFILER_INIT")) {
    ceph_heap_profiler_start();
  }
}
```

Called once during daemon startup. If you set `export CEPH_HEAP_PROFILER_INIT=true` before starting `ceph-mds`, the profiler will begin automatically — useful for catching startup memory issues.

> 📖 **Background – `HEAP_PROFILE_ALLOCATION_INTERVAL`**: This gperftools environment variable controls how often an automatic `.heap` snapshot is taken. The default is roughly every 1 GB of cumulative allocations. You can lower it to get more frequent snapshots.

#### `ceph_heap_profiler_stats()`

```cpp
void ceph_heap_profiler_stats(char *buf, int length)
{
  MallocExtension::instance()->GetStats(buf, length);
}
```

Fills `buf` with a multi-line human-readable summary of TCMalloc's state. The `MallocExtension` singleton is TCMalloc's main control interface.

#### `ceph_heap_release_free_memory()`

```cpp
void ceph_heap_release_free_memory()
{
  MallocExtension::instance()->ReleaseFreeMemory();
}
```

Tells TCMalloc: *"Go through all your free-lists and page caches, and `madvise(MADV_DONTNEED)` the pages back to the OS."* This does **not** free any *in-use* memory — it only releases memory that has already been `free()`'d by user code but TCMalloc was still holding onto for potential reuse.

> 📖 **Background – `MADV_DONTNEED`**: This is a Linux system call hint that tells the kernel: "I don't need this page right now; you can reclaim it." The next time the program touches that page, the kernel transparently allocates a fresh zero page. The RSS drops, but the virtual address space mapping remains intact.

This function is called periodically by the MDS upkeep thread (see §2.6) and also directly via the `heap release` admin command.

#### `ceph_heap_get_release_rate()` / `ceph_heap_set_release_rate()`

```cpp
double ceph_heap_get_release_rate()
{
  return MallocExtension::instance()->GetMemoryReleaseRate();
}

void ceph_heap_set_release_rate(double val)
{
  MallocExtension::instance()->SetMemoryReleaseRate(val);
}
```

The **release rate** controls how aggressively TCMalloc gives memory back to the OS on its own (without `ReleaseFreeMemory()` being called). A value of `0.0` means "never release automatically", and higher values mean "release faster." The default is `1.0`.

#### `ceph_heap_profiler_running()`

```cpp
bool ceph_heap_profiler_running()
{
#ifdef HAVE_LIBTCMALLOC
  return IsHeapProfilerRunning();
#else
  return false;
#endif
}
```

Calls gperftools' `IsHeapProfilerRunning()`. This is checked before `dump` — if the profiler isn't running, dumping is refused with an error message.

> 📖 **Background – `HAVE_LIBTCMALLOC`**: This preprocessor macro is defined in `acconfig.h` (generated by CMake). It is set when the `libtcmalloc` library is found. Even within `heap_profiler.cc` (the TCMalloc-enabled file), some functions are guarded by this macro because they call gperftools heap-profiler APIs that exist only in the full `libtcmalloc` library, not in `libtcmalloc_minimal`.

#### `get_profile_name()` — Profile filename construction

```cpp
static void get_profile_name(char *profile_name, int profile_name_len)
{
  char path[PATH_MAX];
  snprintf(path, sizeof(path), "%s", g_conf()->log_file.c_str());
  char *last_slash = rindex(path, '/');

  if (last_slash == NULL) {
    snprintf(profile_name, profile_name_len, "./%s.profile",
             g_conf()->name.to_cstr());
  }
  else {
    last_slash[1] = '\0';
    snprintf(profile_name, profile_name_len, "%s/%s.profile",
             path, g_conf()->name.to_cstr());
  }
}
```

This private helper builds the **prefix** used for heap profile filenames.

**How it works, step by step:**

1. **Get the log file path**: e.g., `/var/log/ceph/ceph-mds.node1.log`
2. **Find the last `/`**: points to `/ceph-mds.node1.log` → set the character *after* the slash to `\0`, giving `/var/log/ceph/`
3. **Construct the prefix**: `/var/log/ceph//mds.node1.profile`

TCMalloc appends its own numbering: the final files look like:

```
/var/log/ceph/mds.node1.profile.0001.heap
/var/log/ceph/mds.node1.profile.0002.heap
```

If the log file path has **no slashes** (unusual), it falls back to the current working directory: `./mds.node1.profile`.

**Why this design?** Profile files are placed in the *same directory as the log file*. This makes operational sense: operators already know where to look, and the directory is presumably writable by the daemon.

#### `ceph_heap_profiler_start()`

```cpp
void ceph_heap_profiler_start()
{
#ifdef HAVE_LIBTCMALLOC
  char profile_name[PATH_MAX];
  get_profile_name(profile_name, sizeof(profile_name));
  generic_dout(0) << "turning on heap profiler with prefix "
                  << profile_name << dendl;
  HeapProfilerStart(profile_name);
#endif
}
```

1. Constructs the profile filename prefix via `get_profile_name()`.
2. Logs the prefix so the operator can find the output files.
3. Calls gperftools' **`HeapProfilerStart(prefix)`** — from this point forward, every allocation/deallocation is tracked. Periodic snapshots (controlled by `HEAP_PROFILE_ALLOCATION_INTERVAL`) are written automatically.

#### `ceph_heap_profiler_stop()`

```cpp
void ceph_heap_profiler_stop()
{
#ifdef HAVE_LIBTCMALLOC
  HeapProfilerStop();
#endif
}
```

Stops tracking allocations. No more `.heap` files are generated until `start` is called again.

#### `ceph_heap_profiler_dump()`

```cpp
void ceph_heap_profiler_dump(const char *reason)
{
#ifdef HAVE_LIBTCMALLOC
  HeapProfilerDump(reason);
#endif
}
```

Forces an **immediate** `.heap` snapshot. The `reason` string (e.g., `"admin request"`) is embedded in the profile file as a comment.

#### `ceph_heap_profiler_handle_command()` — The command router

This is the **central dispatcher** for all `heap <subcommand>` admin socket commands.

```cpp
#define HEAP_PROFILER_STATS_SIZE 2048

void ceph_heap_profiler_handle_command(const std::vector<std::string>& cmd,
                                       std::ostream& out)
{
#ifdef HAVE_LIBTCMALLOC
  if (cmd.size() == 1 && cmd[0] == "dump") {
    if (!ceph_heap_profiler_running()) {
      out << "heap profiler not running; can't dump";
      return;
    }
    char heap_stats[HEAP_PROFILER_STATS_SIZE];
    ceph_heap_profiler_stats(heap_stats, sizeof(heap_stats));
    out << g_conf()->name << " dumping heap profile now.\n"
        << heap_stats;
    ceph_heap_profiler_dump("admin request");
  } else if (cmd.size() == 1 && cmd[0] == "start_profiler") {
    ceph_heap_profiler_start();
    out << g_conf()->name << " started profiler";
  } else if (cmd.size() == 1 && cmd[0] == "stop_profiler") {
    ceph_heap_profiler_stop();
    out << g_conf()->name << " stopped profiler";
  } else if (cmd.size() == 1 && cmd[0] == "release") {
    ceph_heap_release_free_memory();
    out << g_conf()->name << " releasing free RAM back to system.";
  } else if (cmd.size() == 1 && cmd[0] == "get_release_rate") {
    out << g_conf()->name << " release rate: "
        << std::setprecision(4) << ceph_heap_get_release_rate() << "\n";
  } else if (cmd.size() == 2 && cmd[0] == "set_release_rate") {
    try {
      double val = std::stod(cmd[1]);
      ceph_heap_set_release_rate(val);
      out << g_conf()->name <<  " release rate changed to: "
          << std::setprecision(4) << ceph_heap_get_release_rate() << "\n";
    } catch (...) {
      out << g_conf()->name <<  " *** need an numerical value. ";
    }
  } else
#endif
  if (cmd.size() == 1 && cmd[0] == "stats") {
    char heap_stats[HEAP_PROFILER_STATS_SIZE];
    ceph_heap_profiler_stats(heap_stats, sizeof(heap_stats));
    out << g_conf()->name << " tcmalloc heap stats:"
        << heap_stats;
  } else {
    out << "unknown command " << cmd;
  }
}
```

**Subcommand routing table:**

| Subcommand | What it does | TCMalloc API called |
|---|---|---|
| `dump` | Checks profiler is running, prints current stats, writes a `.heap` file | `IsHeapProfilerRunning()`, `MallocExtension::GetStats()`, `HeapProfilerDump()` |
| `start_profiler` | Starts heap profiling | `HeapProfilerStart()` |
| `stop_profiler` | Stops heap profiling | `HeapProfilerStop()` |
| `release` | Returns free-listed RAM to OS | `MallocExtension::ReleaseFreeMemory()` |
| `get_release_rate` | Prints current release rate | `MallocExtension::GetMemoryReleaseRate()` |
| `set_release_rate <val>` | Changes the release rate | `MallocExtension::SetMemoryReleaseRate()` |
| `stats` | Prints TCMalloc stats | `MallocExtension::GetStats()` |

> **Note the `#ifdef` structure**: The `stats` subcommand is **outside** the `#ifdef HAVE_LIBTCMALLOC` block. This means stats are always available (even with `libtcmalloc_minimal`), while profiling commands (`dump`, `start_profiler`, `stop_profiler`) require the full `libtcmalloc`.

---

### 2.5 `src/perfglue/disabled_heap_profiler.cc` — The no-op stubs

**Role**: Provides the same API as `heap_profiler.cc` but with empty implementations. Compiled when `ALLOCATOR` is **not** `tcmalloc`.

```cpp
#include "heap_profiler.h"

bool ceph_using_tcmalloc() { return false; }

void ceph_heap_profiler_init() { return; }

void ceph_heap_profiler_stats(char *buf, int length) { return; }

void ceph_heap_release_free_memory() { return; }

double ceph_heap_get_release_rate() { return 0; }

void ceph_heap_set_release_rate(double value) { return; }

bool ceph_heap_profiler_running() { return false; }

void ceph_heap_profiler_start() { return; }

void ceph_heap_profiler_stop() { return; }

void ceph_heap_profiler_dump(const char *reason) { return; }

bool ceph_heap_get_numeric_property(const char *property, size_t *value)
{
  return false;
}

bool ceph_heap_set_numeric_property(const char *property, size_t value)
{
  return false;
}

void ceph_heap_profiler_handle_command(const std::vector<std::string>& cmd,
                                       std::ostream& out) { return; }
```

**Key points:**

* `ceph_using_tcmalloc()` returns `false` — the MDS will short-circuit with `"not using tcmalloc"` before any heap command reaches this file.
* `ceph_heap_profiler_stats()` does nothing — the buffer remains uninitialized. (In practice, this is never called because the MDS checks `ceph_using_tcmalloc()` first.)
* All "handle_command" just returns without output.

**Design decision**: Avoids `#ifdef HAVE_TCMALLOC` in every daemon file. The stub pattern keeps the code clean and prevents accidental compilation errors when TCMalloc is absent.

---

### 2.6 `src/mds/MDSDaemon.cc` — MDS command registration & dispatch

**Role**: This is the **MDS daemon's main file**. It is where admin socket commands are **registered** and **dispatched**. For memory profiling, it:

1. Includes the heap profiler header.
2. Registers the `heap` command with the admin socket.
3. Dispatches incoming `heap` commands to `ceph_heap_profiler_handle_command()`.

#### Includes (lines 71–72)

```cpp
#include "perfglue/cpu_profiler.h"
#include "perfglue/heap_profiler.h"
```

These bring in the wrapper API declarations.

#### `MDSSocketHook` — The admin socket callback class (lines 128–149)

```cpp
class MDSSocketHook : public AdminSocketHook {
  MDSDaemon *mds;
public:
  explicit MDSSocketHook(MDSDaemon *m) : mds(m) {}
  int call(
    std::string_view command,
    const cmdmap_t& cmdmap,
    const bufferlist&,
    Formatter *f,
    std::ostream& errss,
    ceph::buffer::list& out) override {
    ceph_abort("should go to call_async");
  }
  void call_async(
    std::string_view command,
    const cmdmap_t& cmdmap,
    Formatter *f,
    const bufferlist& inbl,
    asok_finisher on_finish) override {
    mds->asok_command(command, cmdmap, f, inbl, on_finish);
  }
};
```

**Explanation**: The admin socket framework uses a hook pattern. Each daemon registers a hook object for each command. When a command arrives, the admin socket calls `call_async()`, which forwards to `MDSDaemon::asok_command()`.

> 📖 **Background – AdminSocket**: The AdminSocket is a Unix domain socket (typically at `/var/run/ceph/ceph-mds.*.asok`). The `ceph tell` CLI sends commands to this socket, and commands are dispatched to the registered hook.

#### Command registration: `set_up_admin_socket()` (lines 568–575)

```cpp
  r = admin_socket->register_command(
    "heap " \
    "name=heapcmd,type=CephChoices,strings="\
    "dump|start_profiler|stop_profiler|release|get_release_rate|set_release_rate|stats " \
    "name=value,type=CephString,req=false",
    asok_hook,
    "show heap usage info (available only if compiled with tcmalloc)");
  ceph_assert(r == 0);
```

**What this does:**

1. Registers the string `"heap"` as a recognised admin socket command.
2. Declares a **required parameter** `heapcmd` of type `CephChoices` — the user must pick one of: `dump`, `start_profiler`, `stop_profiler`, `release`, `get_release_rate`, `set_release_rate`, `stats`.
3. Declares an **optional parameter** `value` of type `CephString` — used only by `set_release_rate`.
4. Associates this command with the `asok_hook` object (the `MDSSocketHook` instance).
5. Provides a help string that explicitly notes "available only if compiled with tcmalloc".

The `register_command` call returns 0 on success. The `ceph_assert(r == 0)` is a hard crash if registration fails — acceptable because this is startup-time code and a failure here indicates a programming bug.

#### Command dispatch: `asok_command()` (lines 202–219)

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

**Step-by-step:**

1. **TCMalloc check** (`ceph_using_tcmalloc()`): If the build doesn't use TCMalloc, immediately return `EOPNOTSUPP` ("Operation not supported"). The operator sees `"not using tcmalloc"`.

2. **Extract the subcommand**: `cmd_getval(cmdmap, "heapcmd", heapcmd)` retrieves the user's chosen subcommand (e.g., `"dump"`).

3. **Tokenize**: `get_str_vec(heapcmd, heapcmd_vec)` splits the subcommand string into a vector. Usually this is a single element like `["dump"]`.

4. **Optional value**: If the user provided a `value` parameter (e.g., for `set_release_rate 2.0`), append it to the vector so it becomes `["set_release_rate", "2.0"]`.

5. **Delegate**: Call `ceph_heap_profiler_handle_command(heapcmd_vec, outss)` — this is the function in `heap_profiler.cc` (§2.4) that switches on the subcommand and calls the appropriate TCMalloc API.

6. **Return output**: Append the output stringstream to the response buffer.

---

### 2.7 `src/mds/MDCache.cc` — Memory statistics & periodic release

**Role**: `MDCache` is the MDS's main metadata cache subsystem. It touches memory profiling in two ways:

1. **Reporting memory stats** via perf counters.
2. **Periodically releasing free memory** back to the OS.

#### Include (line 106)

```cpp
#include "perfglue/heap_profiler.h"
```

Brings in `ceph_heap_release_free_memory()`.

#### `check_memory_usage()` — Memory statistics reporting (lines 8056–8086)

```cpp
void MDCache::check_memory_usage()
{
  MemoryModel::mem_snap_t memory_snap;

  if (upkeep_memory_stats) {
    auto maybe_memory_snap = upkeep_memory_stats->full_sample();
    if (maybe_memory_snap) {
      memory_snap = *maybe_memory_snap;
    }
  }

  // check client caps
  ceph_assert(CInode::count() == inode_map.size() + snap_inode_map.size() + num_shadow_inodes);
  double caps_per_inode = 0.0;
  if (CInode::count())
    caps_per_inode = (double)Capability::count() / (double)CInode::count();

  dout(2) << "Memory usage: "
          << " total " << memory_snap.get_total()
          << ", rss " << memory_snap.get_rss()
          << ", heap " << memory_snap.get_heap()
          << ", baseline " << upkeep_mem_baseline.get_heap()
          << ", " << num_inodes_with_caps << " / " << CInode::count() << " inodes have caps"
          << ", " << Capability::count() << " caps, " << caps_per_inode << " caps per inode"
          << dendl;

  mds->update_mlogger();
  mds->mlogger->set(l_mdm_rss, memory_snap.get_rss());
  mds->mlogger->set(l_mdm_heap, memory_snap.get_heap());
}
```

**Explanation:**

1. **`MemoryModel::mem_snap_t`**: A snapshot structure (defined in `common/MemoryModel.h`) that reads `/proc/self/status` and `/proc/self/maps` to get total virtual memory, RSS, and heap size. This is **not** TCMalloc-specific; it works with any allocator.

2. **Logging**: Prints total memory, RSS, heap size, and a baseline (captured at MDS startup). This appears in the MDS log at debug level 2.

3. **Perf counters**: Sets `l_mdm_rss` and `l_mdm_heap` — these are the counters you see in `ceph daemon mds.<id> perf dump` under the `mds_mem` section. The enum `l_mdm_heap` is defined in `MDSRank.h` (line 126).

#### `upkeep_main()` — Periodic free memory release (lines 14758–14831)

```cpp
void MDCache::upkeep_main(void)
{
  ceph_pthread_setname("mds-cache-trim");
  std::unique_lock lock(upkeep_mutex);

  // ... (memory model init, trim loops) ...

    since = now-upkeep_last_release;
    auto release_interval = clock::duration(
        g_conf().get_val<std::chrono::seconds>("mds_cache_release_free_interval"));
    if (since >= release_interval*.90) {
      /* XXX not necessary once MDCache uses PriorityCache */
      dout(10) << "releasing free memory" << dendl;
      ceph_heap_release_free_memory();
      upkeep_last_release = clock::now();
    }

  // ... (wait for next interval) ...
}
```

**Explanation:**

This is the MDS's **upkeep thread** — a background thread that periodically trims the metadata cache and releases free memory. The relevant part:

1. **Checks the time elapsed** since the last release.
2. **If the interval has elapsed** (configured by `mds_cache_release_free_interval`, default 10 seconds), calls `ceph_heap_release_free_memory()`.
3. This ensures that even if no operator manually runs `heap release`, the MDS is continuously returning unused memory to the OS.

**Why this exists**: TCMalloc is deliberately conservative about returning memory to the OS (for performance). In a long-running MDS, this can cause RSS to remain inflated long after the cached metadata has been trimmed. This periodic release prevents that.

---

### 2.8 `src/mds/MDSRank.h` / `MDSRank.cc` — Perf counter definitions

**Role**: Defines the `l_mdm_heap` perf counter that reports heap size.

#### `MDSRank.h` — Enum definition (lines 110–128)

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
  l_mdm_heap,
  l_mdm_last,
};
```

`l_mdm_heap` is the perf counter ID used to track heap size. It sits among other memory-utilization counters like inode count (`l_mdm_ino`), directory count (`l_mdm_dir`), and RSS (`l_mdm_rss`).

#### `MDSRank.cc` — Counter registration (line 3838)

```cpp
    mdm_plb.add_u64(l_mdm_heap, "heap", "Heap size");
```

Registers `l_mdm_heap` as a gauge (not a counter), labeled `"heap"` with description `"Heap size"`. This is what appears in the output of `ceph daemon mds.<id> perf dump`.

---

## 3. End-to-End Flow Diagram

### ASCII Flow

```
Operator runs:
  $ ceph tell mds.a heap dump

        │
        ▼
┌─────────────────────────────┐
│   ceph CLI (client side)    │
│   Serialises command to     │
│   JSON and sends to         │
│   AdminSocket via unix      │
│   domain socket             │
│   (/var/run/ceph/...asok)   │
└───────────────┬─────────────┘
                │
                ▼
┌─────────────────────────────┐
│   AdminSocket listener      │
│   (common/admin_socket.cc)  │
│   Parses JSON, looks up     │
│   "heap" in command table   │
│   Calls registered hook     │
└───────────────┬─────────────┘
                │
                ▼
┌─────────────────────────────┐
│   MDSSocketHook::call_async │
│   (MDSDaemon.cc:146)        │
│   Forwards to:              │
│   mds->asok_command(...)    │
└───────────────┬─────────────┘
                │
                ▼
┌─────────────────────────────┐
│   MDSDaemon::asok_command   │
│   (MDSDaemon.cc:202–219)    │
│                             │
│   1. ceph_using_tcmalloc()  │
│      → true? continue       │
│      → false? return error  │
│                             │
│   2. Extract "heapcmd"      │
│      → heapcmd_vec=["dump"] │
│                             │
│   3. Call:                  │
│   ceph_heap_profiler_       │
│     handle_command(vec,out) │
└───────────────┬─────────────┘
                │
                ▼
┌─────────────────────────────┐
│   ceph_heap_profiler_       │
│     handle_command()        │
│   (heap_profiler.cc:147)    │
│                             │
│   switch on cmd[0]:         │
│   "dump" →                  │
│     1. IsHeapProfilerRunning│
│        → false? error msg   │
│     2. GetStats() → print   │
│     3. HeapProfilerDump     │
│        ("admin request")    │
│          │                  │
│          ▼                  │
│   Writes .heap file to disk │
└─────────────────────────────┘
```

### Mermaid Diagram

```mermaid
sequenceDiagram
    participant Op as Operator (ceph CLI)
    participant AS as AdminSocket
    participant Hook as MDSSocketHook
    participant Daemon as MDSDaemon::asok_command
    participant HP as heap_profiler.cc
    participant TC as TCMalloc (gperftools)
    participant FS as Filesystem (.heap file)

    Op->>AS: ceph tell mds.a heap dump
    AS->>Hook: call_async("heap", {heapcmd:"dump"})
    Hook->>Daemon: asok_command("heap", ...)
    Daemon->>HP: ceph_using_tcmalloc()
    HP-->>Daemon: true
    Daemon->>HP: ceph_heap_profiler_handle_command(["dump"], out)
    HP->>TC: IsHeapProfilerRunning()
    TC-->>HP: true
    HP->>TC: MallocExtension::GetStats()
    TC-->>HP: stats text
    HP->>TC: HeapProfilerDump("admin request")
    TC->>FS: writes mds.a.profile.NNNN.heap
    HP-->>Daemon: output text (stats + "dumping now")
    Daemon-->>Op: response text
```

---

## 4. TCMalloc API Glossary

Below is every TCMalloc / gperftools function called by the MDS codebase:

### `HeapProfilerStart(const char *prefix)`

```cpp
// Defined in: <gperftools/heap-profiler.h>
void HeapProfilerStart(const char *prefix);
```

* **What it does internally**: Installs hooks into TCMalloc's allocation/deallocation path so that every `malloc`/`free` is tracked with a call stack. Periodic snapshots are written to files named `<prefix>.NNNN.heap`.
* **MDS usage**: Called in `ceph_heap_profiler_start()`. The prefix is constructed from the log file directory + daemon name (e.g., `/var/log/ceph/mds.a.profile`).

---

### `HeapProfilerStop()`

```cpp
void HeapProfilerStop();
```

* **What it does internally**: Removes the allocation tracking hooks. Future allocations are not recorded. Does *not* write a final snapshot (you should call `Dump` first if you want one).
* **MDS usage**: Called in `ceph_heap_profiler_stop()` when the operator issues `heap stop_profiler`.

---

### `HeapProfilerDump(const char *reason)`

```cpp
void HeapProfilerDump(const char *reason);
```

* **What it does internally**: Takes an immediate snapshot of all currently live allocations (those that have been `malloc`'d but not `free`'d), groups them by call stack, and writes the result to the next numbered `.heap` file. The `reason` string is included as a comment.
* **MDS usage**: Called in `ceph_heap_profiler_dump("admin request")` when the operator issues `heap dump`.

---

### `IsHeapProfilerRunning()`

```cpp
int IsHeapProfilerRunning();
```

* **What it does internally**: Returns non-zero if `HeapProfilerStart` has been called and `HeapProfilerStop` has not.
* **MDS usage**: Called in `ceph_heap_profiler_running()`. Checked before `dump` to avoid a crash/no-op.

---

### `MallocExtension::instance()`

```cpp
// Defined in: <gperftools/malloc_extension.h>
static MallocExtension* MallocExtension::instance();
```

* **What it does internally**: Returns a singleton object that provides access to TCMalloc's internal state and control knobs.
* **MDS usage**: Used to access `GetStats()`, `ReleaseFreeMemory()`, `GetMemoryReleaseRate()`, `SetMemoryReleaseRate()`, etc.

---

### `MallocExtension::GetStats(char *buf, int length)`

```cpp
void GetStats(char *buf, int length);
```

* **What it does internally**: Fills `buf` with a multi-line text summary of TCMalloc's internal state (current heap size, free-list sizes, page-stack sizes, thread cache sizes, etc.).
* **MDS usage**: Called by both `heap stats` and `heap dump` subcommands. The output is returned to the operator.

---

### `MallocExtension::ReleaseFreeMemory()`

```cpp
void ReleaseFreeMemory();
```

* **What it does internally**: Iterates over all free-lists and page heaps, and calls `madvise(MADV_DONTNEED)` on unmapped spans, releasing physical memory back to the OS without invalidating virtual mappings.
* **MDS usage**: Called by `heap release` command and periodically by the MDS upkeep thread (every `mds_cache_release_free_interval` seconds).

---

### `MallocExtension::GetMemoryReleaseRate()`

```cpp
double GetMemoryReleaseRate();
```

* **What it does internally**: Returns the rate at which TCMalloc automatically releases memory. A value of 0 means "never release automatically."
* **MDS usage**: Called by `heap get_release_rate`.

---

### `MallocExtension::SetMemoryReleaseRate(double rate)`

```cpp
void SetMemoryReleaseRate(double rate);
```

* **What it does internally**: Sets how aggressively TCMalloc automatically gives back free memory. Higher = more aggressive.
* **MDS usage**: Called by `heap set_release_rate <value>`.

---

### `MallocExtension::GetNumericProperty(const char *, size_t *)`

```cpp
bool GetNumericProperty(const char *property, size_t *value);
```

* **What it does internally**: Retrieves a specific numeric metric. Common properties: `"generic.current_allocated_bytes"`, `"generic.heap_size"`, `"tcmalloc.pageheap_free_bytes"`.
* **MDS usage**: Wrapped by `ceph_heap_get_numeric_property()`. Not directly called by the heap command path, but available for other uses in Ceph.

---

## 5. How to Read a Heap Profile Output

After running `ceph tell mds.a heap dump`, you'll have a file like:

```
/var/log/ceph/mds.a.profile.0001.heap
```

You analyze it with the **pprof** tool:

```bash
google-pprof --text /usr/bin/ceph-mds /var/log/ceph/mds.a.profile.0001.heap
```

### Example output

```
Total: 3.7 MB
     1.9  51.1%  51.1%      1.9  51.1% ceph::log::Log::create_entry
     0.5  13.5%  64.6%      0.5  13.5% std::string::_Rep::_S_create
     0.3   8.1%  72.7%      0.3   8.1% CInode::CInode
     0.2   5.4%  78.1%      1.2  32.4% MDCache::open_root
     0.1   2.7%  80.8%      0.1   2.7% bufferptr::bufferptr
```

**Column-by-column explanation:**

| Column | Example | Meaning |
|---|---|---|
| Column 1 (MB) | `1.9` | Memory (in MB) directly allocated **by this function** (self / flat). Does *not* include memory allocated by functions it calls. |
| Column 2 (%) | `51.1%` | That 1.9 MB as a percentage of the total 3.7 MB. |
| Column 3 (cumulative %) | `51.1%` | Cumulative percentage up to and including this row. The second row shows `64.6%` = 51.1% + 13.5%. |
| Column 4 (MB) | `1.9` | Memory allocated by this function **and all functions it calls** (cumulative). For leaf functions (no outgoing calls), this equals column 1. |
| Column 5 (%) | `51.1%` | Column 4 as a percentage of total. |
| Column 6 | `ceph::log::Log::create_entry` | The function name (demangled C++ symbol). |

**Interpreting the example:**

* `ceph::log::Log::create_entry` is responsible for 51.1% of all live allocations. This is the MDS's logging subsystem allocating log entry objects.
* `std::string::_Rep::_S_create` is standard C++ string allocation — 13.5% of live memory. This is expected in a string-heavy codebase.
* `CInode::CInode` (the inode constructor) accounts for 8.1%. Each inode cached by the MDS costs memory.
* `MDCache::open_root` allocated 0.2 MB itself, but functions it called allocated an additional 1.0 MB (total 1.2 MB / 32.4%). This shows a big call tree.

### Tips

* **Focus on column 1** (flat/self) to find functions that directly allocate the most memory.
* **Focus on column 4** (cumulative) to find call chains that are responsible for the most memory.
* Use `--pdf` or `--svg` instead of `--text` for a visual call graph:

```bash
google-pprof --svg /usr/bin/ceph-mds /var/log/ceph/mds.a.profile.0001.heap > heap.svg
```

---

## 6. Common Pitfalls & Gotchas

### 1. "not using tcmalloc"

**Symptom**: `ceph tell mds.a heap dump` returns `"not using tcmalloc"`.

**Cause**: The MDS binary was compiled without TCMalloc. The `disabled_heap_profiler.cc` stubs are linked.

**Fix**: Rebuild with `-DALLOCATOR=tcmalloc`:

```bash
cmake -DALLOCATOR=tcmalloc ...
```

Ensure `libgperftools-dev` (or `gperftools-devel`) is installed.

---

### 2. "heap profiler not running; can't dump"

**Symptom**: `ceph tell mds.a heap dump` returns `"heap profiler not running; can't dump"`.

**Cause**: You need to **start** the profiler before you can dump. The profiler is *not* running by default.

**Fix**: Start it first:

```bash
ceph tell mds.a heap start_profiler
# ... wait for the activity you want to profile ...
ceph tell mds.a heap dump
```

---

### 3. Missing `google-pprof` / `pprof`

**Symptom**: You have `.heap` files but can't analyze them.

**Fix**: Install the pprof tool:

```bash
# Debian/Ubuntu
sudo apt install google-perftools

# RHEL/CentOS
sudo yum install gperftools

# The binary might be called 'pprof' or 'google-pprof'
```

---

### 4. Profile files not appearing

**Symptom**: `heap dump` succeeds (returns stats) but you can't find the `.heap` file.

**Cause**: The file is written to the directory containing the MDS log file. Check:

```bash
# Find where your MDS logs go:
ceph config get mds.a log_file
# Default is usually /var/log/ceph/ceph-mds.<hostname>.log
# Profile files will be in the same directory:
ls /var/log/ceph/*.heap
```

Also check **permissions**: the `ceph` user must have write access to that directory.

---

### 5. Forgetting to stop the profiler

**Symptom**: The MDS runs with the profiler enabled for days, and storage fills with `.heap` files.

**Cause**: `HeapProfilerStart()` causes TCMalloc to write a new snapshot every `HEAP_PROFILE_ALLOCATION_INTERVAL` bytes of cumulative allocation (default ≈1 GB). Over days, this can produce thousands of files.

**Fix**: Always stop the profiler when you're done:

```bash
ceph tell mds.a heap stop_profiler
```

Or set the environment variable `HEAP_PROFILE_ALLOCATION_INTERVAL` to a very high value if you only want manual dumps.

---

### 6. `libtcmalloc` vs `libtcmalloc_minimal`

**Symptom**: TCMalloc is the allocator (`ceph_using_tcmalloc()` returns true), but `start_profiler` / `dump` / `stop_profiler` silently do nothing.

**Cause**: The build linked against `libtcmalloc_minimal`, which does **not** include the heap profiler. The `#ifdef HAVE_LIBTCMALLOC` guards inside `heap_profiler.cc` cause the profiling functions to be empty.

**Fix**: Install the **full** tcmalloc library:

```bash
# Debian/Ubuntu
sudo apt install libgoogle-perftools-dev

# RHEL/CentOS
sudo yum install gperftools-devel
```

Then rebuild Ceph. Verify with:

```bash
ldd /usr/bin/ceph-mds | grep tcmalloc
# Should show libtcmalloc.so (NOT libtcmalloc_minimal.so)
```

---

### 7. RSS doesn't drop after `heap release`

**Symptom**: You run `ceph tell mds.a heap release` but RSS (as seen in `top`) barely changes.

**Cause**: `ReleaseFreeMemory()` only returns memory that is **already free** in TCMalloc's free-lists. If the memory is still held by MDS data structures (inodes, dentries, capabilities), it cannot be released.

**Fix**: First reduce the cache (e.g., `ceph config set mds mds_cache_memory_limit <lower_value>`), wait for the MDS to trim, *then* run `heap release`.

---

### 8. Thread safety of profiling commands

All heap profiling commands go through `MDSDaemon::asok_command()`, which runs on the AdminSocket's event-processing thread. The profiling API in gperftools is thread-safe, so issuing `heap dump` while the MDS is processing client requests is safe. However:

* The snapshot reflects allocations **at the instant** `HeapProfilerDump()` is called.
* Allocations happening concurrently on other threads may or may not appear in the snapshot (race window is tiny).

---

### 9. The upkeep thread's automatic release

The MDS has a background thread (`MDCache::upkeep_main`) that automatically calls `ceph_heap_release_free_memory()` every `mds_cache_release_free_interval` seconds (default 10). This means:

* You **don't have to** manually run `heap release` in normal operation.
* If you set `mds_cache_release_free_interval` to `0`, automatic release is disabled.
* The manual `heap release` command is useful for **forcing** an immediate release, e.g., before taking a memory measurement.
