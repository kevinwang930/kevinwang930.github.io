---
title: "JVM Runtime Inspection: Built-in JDK Tools"
date: 2026-10-18T10:00:00+02:00
categories:
- java
- jvm
tags:
- jvm
- diagnostics
keywords:
- jps
- jcmd
- jstack
- jmap
- jstat
- jinfo
- jhsdb
- NMT
---

Runtime inspection of a HotSpot JVM—covering heap and native memory, GC behavior, thread states, JIT compilation, and VM configuration—is performed by seven built-in OpenJDK utilities (`jps`, `jstat`, `jcmd`, `jstack`, `jmap`, `jinfo`, `jhsdb`). All seven are implemented within OpenJDK on top of three HotSpot diagnostic interfaces.

<!--more-->

---

## 1. Overview

Every standard JDK diagnostic tool is included in the OpenJDK repository, pairing a command-line module (`src/jdk.jcmd/` or `src/jdk.hotspot.agent/`) with one of three runtime inspection interfaces provided by HotSpot (`src/hotspot/`). They differ fundamentally in execution context (out-of-process vs. in-VM), IPC transport, and pause semantics.

### 1.1 HotSpot PerfData Shared Memory

Implemented in `src/hotspot/share/runtime/perfMemory.cpp`, `src/hotspot/os/posix/perfMemory_posix.cpp`, and `src/hotspot/share/runtime/perfData.cpp` (consumed by `jps` and `jstat` via `jdk.internal.jvmstat`).

During VM initialization, HotSpot creates a memory-mapped file at `/tmp/hsperfdata_<user>/<pid>` and exports two categories of data into it: immutable process metadata (`sun.rt.javaCommand`, `sun.rt.jvmArgs`, `sun.rt.jvmFlags`) and continuously updated runtime counters (generation capacity and occupancy, GC counts and pause times, classloading totals, and JIT compilation metrics). External tools map this file read-only directly from the filesystem. Because no signal, socket attach, or safepoint is involved, PerfData sampling introduces no stop-the-world pause on mutator threads.

Availability depends on the default `-XX:+UsePerfData` flag and filesystem visibility; JVMs started with `-XX:-UsePerfData`, owned by a different user, or isolated in a separate `/tmp` mount namespace are not discoverable through this interface.

### 1.2 Attach API and HotSpot Attach Listener

Implemented on the client side in `src/jdk.attach/linux/classes/sun/tools/attach/VirtualMachineImpl.java` and inside HotSpot in `src/hotspot/share/services/attachListener.cpp`, `src/hotspot/os/posix/attachListener_posix.cpp`, and `src/hotspot/share/services/diagnosticCommand.cpp` (consumed by `jcmd`, `jstack`, `jmap`, and `jinfo`).

Rather than keeping an IPC listener open from startup, HotSpot initializes its attach server lazily:

1. The client creates a sentinel file (`.attach_pid<pid>`) and sends `SIGQUIT` to the target JVM.
2. HotSpot's Signal Dispatcher thread detects `.attach_pid<pid>` and spawns the **Attach Listener** thread, which binds a Unix domain socket at `/tmp/.java_pid<pid>`.
3. The client connects to `/tmp/.java_pid<pid>` and transmits an attach operation (`"jcmd"`, `"threaddump"`, `"inspectheap"`, `"dumpheap"`, `"printflag"`, or `"setflag"`) along with its arguments.
4. HotSpot executes the operation directly within the target VM and streams the output back over the socket.

Pause impact depends on the requested operation: configuration queries (`VM.flags`, `printflag`, `VM.metaspace basic`) run without stopping mutators, whereas consistent heap or thread snapshots (`VM_GC_HeapInspection`, `VM_HeapDumper`, `VM_PrintThreads`) must bring all Java threads to a VM safepoint.

### 1.3 HotSpot Serviceability Agent (SA)

Implemented in `src/jdk.hotspot.agent/share/classes/sun/jvm/hotspot/SALauncher.java` and Linux native library `src/jdk.hotspot.agent/linux/native/libsaproc/ps_proc.c`, relying on internal C++ layout metadata exported by HotSpot in `gHotSpotVMStructs` (`src/hotspot/share/runtime/vmStructs.cpp`) (consumed by `jhsdb`).

Unlike the Attach API, the Serviceability Agent performs inspection entirely outside the target JVM using OS-level debugging primitives. On Linux, `libsaproc` invokes `ptrace(PTRACE_ATTACH)` to suspend all OS threads of the target process, reads raw address-space memory through `/proc/<pid>/mem`, and reconstructs HotSpot C++ structures, Java thread stacks, and heap objects by resolving offsets from `gHotSpotVMStructs` in `libjvm.so`.

Because SA requires neither an active Attach Listener nor cooperation from the JVM to reach a safepoint, it can inspect an unresponsive process or an offline core dump (`--exe` + `--core`). The trade-off is that the entire OS process remains frozen for the duration of attachment, and heap reads reflect raw memory without prior garbage collection.

---

## 2. Built-in JDK Inspection Tools

All seven tools ship with the JDK and live directly in the OpenJDK repository (`src/jdk.jcmd/` and `src/jdk.hotspot.agent/`):

| Tool | OpenJDK Source Module | Underlying Interface | Pause Impact | Primary Diagnostic Scope |
|------|-----------------------|----------------------|--------------|--------------------------|
| **`jps`** | `jdk.jcmd` | 1.1 PerfData `mmap` | None | Discover local JVM PIDs, main class, args, and VM flags |
| **`jstat`** | `jdk.jcmd` | 1.1 PerfData `mmap` | None | Continuous GC, heap, Metaspace, classloading, and JIT counters |
| **`jcmd`** | `jdk.jcmd` | 1.2 Attach API (`DCmd`) | Safepoint for heap/thread snapshots | Unified tool: heap, GC, threads, flags, NMT, Metaspace, JFR |
| **`jstack`** | `jdk.jcmd` | 1.2 Attach API (`threaddump`) | Brief safepoint | Thread stack traces, lock ownership, deadlock detection |
| **`jmap`** | `jdk.jcmd` | 1.2 Attach API (`inspectheap` / `dumpheap`) | Safepoint (+ optional Full GC) | Class histograms, HPROF dumps, finalizer & classloader info |
| **`jinfo`** | `jdk.jcmd` | 1.2 Attach API (`printflag` / `setflag`) | None | View VM flags & system properties; toggle manageable flags live |
| **`jhsdb`** | `jdk.hotspot.agent` | 1.3 Serviceability Agent (`ptrace`) | Freezes entire OS process | Heap, threads, and flags on hung JVMs or offline core dumps |

> **Production rule of thumb:** Start with zero-pause tools (`jps`, `jstat`), prefer `jcmd` for live diagnostics (Oracle's unified successor to `jstack`/`jmap`/`jinfo`), and reserve `jhsdb` for unresponsive JVMs or post-mortem core dumps.

### 2.1 `jps` — Process Discovery

* **OpenJDK source**: `src/jdk.jcmd/share/classes/sun/tools/jps/Jps.java` (using `jdk.internal.jvmstat`).
* **Interface (PerfData `mmap`)**: Scans `/tmp/hsperfdata_<user>/` and reads metadata counters (`sun.rt.javaCommand`, `sun.rt.jvmArgs`, `sun.rt.jvmFlags`) directly from each JVM's shared-memory PerfData file—no attach handshake and zero impact on running JVMs.

| Command | Output |
|---------|--------|
| `jps` | PID and short main class or JAR name |
| `jps -q` | PIDs only |
| `jps -l` | Full package-qualified main class or full JAR path |
| `jps -m` | Arguments passed to `main()` |
| `jps -v` | JVM flags (e.g., `-Xmx`, GC selection) |
| `jps -lvm` | Combined full class/JAR, main args, and JVM flags |

```text
$ jps -lvm
4120 com.example.SessionService --port=8080 -Xms512m -Xmx2g -XX:+UseG1GC
9812 jdk.jcmd/sun.tools.jps.Jps -lvm
```

### 2.2 `jstat` — Zero-Pause Telemetry (GC, Classloading, JIT)

* **OpenJDK source**: `src/jdk.jcmd/share/classes/sun/tools/jstat/Jstat.java` (using `jdk.internal.jvmstat`).
* **Interface (PerfData `mmap`)**: Maps `/tmp/hsperfdata_<user>/<pid>` read-only and polls HotSpot's `PerfCounter` values every `<interval>` (milliseconds, or append `s` for seconds) for `<count>` samples (or continuously if omitted). Mutator threads never pause.

| Command | Area | What It Samples |
|---------|------|-----------------|
| `jstat -gc <pid> [<interval> [<count>]]` | GC / Heap | Capacity and used KB of each generation, plus GC counts and pause times |
| `jstat -gcutil <pid> [<interval> [<count>]]` | GC / Heap | Space occupancy as percentages (`S0`, `S1`, `E`, `O`, `M`, `CCS`) and GC totals |
| `jstat -gccause <pid>` | GC / Heap | `-gcutil` columns plus cause of the last (`LGCC`) and current (`GCC`) collection |
| `jstat -gcmetacapacity <pid>` | Metaspace | Minimum, current, and maximum Metaspace and compressed class space capacity |
| `jstat -class <pid>` | Classloading | Loaded/unloaded class counts, bytes, and total classloading time |
| `jstat -compiler <pid>` | JIT | Total JIT compilations, failed compilations, and last compiled method |
| `jstat -printcompilation <pid>` | JIT | Most recently compiled method and bytecode size |

**`jstat -gc` columns** (defined in `src/jdk.jcmd/share/classes/sun/tools/jstat/resources/jstat_options`):

| Column | Unit | PerfData Counter | Meaning |
|--------|------|------------------|---------|
| `S0C` | KB | `sun.gc.generation.0.space.1.capacity` | Current Survivor 0 space capacity |
| `S1C` | KB | `sun.gc.generation.0.space.2.capacity` | Current Survivor 1 space capacity |
| `S0U` | KB | `sun.gc.generation.0.space.1.used` | Survivor 0 space utilization |
| `S1U` | KB | `sun.gc.generation.0.space.2.used` | Survivor 1 space utilization |
| `EC` | KB | `sun.gc.generation.0.space.0.capacity` | Current Eden space capacity |
| `EU` | KB | `sun.gc.generation.0.space.0.used` | Eden space utilization |
| `OC` | KB | `sun.gc.generation.1.space.0.capacity` | Current Old generation capacity |
| `OU` | KB | `sun.gc.generation.1.space.0.used` | Old generation utilization |
| `MC` | KB | `sun.gc.metaspace.capacity` | Current Metaspace committed capacity |
| `MU` | KB | `sun.gc.metaspace.used` | Metaspace utilization |
| `CCSC` | KB | `sun.gc.compressedclassspace.capacity` | Current Compressed Class Space committed capacity |
| `CCSU` | KB | `sun.gc.compressedclassspace.used` | Compressed Class Space utilization |
| `YGC` | count | `sun.gc.collector.0.invocations` | Cumulative number of young-generation GC events |
| `YGCT` | s | `sun.gc.collector.0.time` | Cumulative young-generation GC pause time |
| `FGC` | count | `sun.gc.collector.1.invocations` | Cumulative number of full GC events |
| `FGCT` | s | `sun.gc.collector.1.time` | Cumulative full GC pause time |
| `CGC` | count | `sun.gc.collector.2.invocations` | Cumulative number of concurrent GC stop-the-world phases (e.g., G1 Remark and Cleanup) |
| `CGCT` | s | `sun.gc.collector.2.time` | Cumulative stop-the-world time spent in concurrent GC phases |
| `GCT` | s | `collector.{0,1,2}.time` sum | Total cumulative GC pause time (`YGCT + FGCT + CGCT`) |

*(Under G1 GC, `S0C` and `S0U` are always `0.0` because G1 exposes its survivor regions under `S1C`/`S1U`. `jstat -gcutil` replaces each `*C`/`*U` pair with a single percentage column—`S0`, `S1`, `E`, `O`, `M`, `CCS`—while keeping the identical `YGC` through `GCT` columns.)*

**Reading a heap leak signal (`jstat -gcutil 4120 5000 6`):**

```text
  S0     S1     E      O      M     CCS      YGC     YGCT     FGC    FGCT     CGC     CGCT       GCT
  0.00  48.00  80.00  41.00  94.10  90.20    120    1.840       2   0.310       3    0.040     2.190
  0.00  52.00  22.00  48.00  94.11  90.20    128    1.960       2   0.310       3    0.040     2.310
  0.00   0.00   8.00  74.00  94.12  90.21    136    2.080       3   0.640       4    0.055     2.775
  0.00  46.00  70.00  76.00  94.12  90.21    144    2.200       3   0.640       4    0.055     2.895
  0.00  50.00  18.00  83.00  94.13  90.22    152    2.320       3   0.640       4    0.055     3.015
  0.00   0.00   5.00  91.00  94.14  90.22    160    2.440       4   0.980       5    0.070     3.490
```

Eden (`E`) naturally oscillates across young collections (`YGC` 120 -> 160), while Old (`O`) climbs steadily from `41%` to `91%` and remains high even after full collections (`FGC` 2 -> 4)—a classic retained-object leak signature.

### 2.3 `jcmd` — The Unified Diagnostic Tool

* **OpenJDK source**: `src/jdk.jcmd/share/classes/sun/tools/jcmd/JCmd.java`, dispatched in HotSpot via `attachListener.cpp` (`jcmd`) -> `diagnosticCommand.cpp` (`DCmd::parse_and_execute`).
* **Interface (Attach API -> `DCmd`)**: Connects to `/tmp/.java_pid<pid>`, sends `"jcmd"` + subcommand, and executes the matching C++ `DCmd` subclass inside HotSpot. Because `jcmd` exposes the full Diagnostic Command framework, it covers threads, heap/GC, native memory, VM flags, and Flight Recorder in one consistent CLI:

| Area | Command | What It Does |
|------|---------|--------------|
| **Discovery** | `jcmd <pid> help` | Lists every diagnostic command supported by the target JVM |
| **Threads** | `jcmd <pid> Thread.print -l` | Full thread dump with lock info and deadlock detection (replaces `jstack -l`) |
| **Heap & GC** | `jcmd <pid> GC.heap_info` | Reserved, committed, and used bytes per generation (includes unreachable garbage) |
| **Heap & GC** | `jcmd <pid> GC.class_histogram` | Instance count and shallow bytes per class (runs Full GC first; `-all=true` skips GC) |
| **Heap & GC** | `jcmd <pid> GC.heap_dump -gz=1 <file>` | Gzipped HPROF dump of live objects (`-all=true` skips Full GC; `-parallel=<n>` sets writer threads) |
| **Heap & GC** | `jcmd <pid> GC.finalizer_info` | Unreachable instances still held alive by the finalizer queue (`GC.run_finalization` drains it) |
| **Native Memory** | `jcmd <pid> VM.native_memory summary` | Native Memory Tracking (NMT) breakdown—Heap, Metaspace (`Class`), Threads, Code Cache, `Internal`/Direct Buffers (requires `-XX:NativeMemoryTracking=summary` or `detail`; use `baseline` + `summary.diff` to spot native RSS leaks) |
| **Metaspace** | `jcmd <pid> VM.metaspace basic` | Metaspace usage without a safepoint (`VM.classloader_stats` splits usage by classloader) |
| **VM Config** | `jcmd <pid> VM.flags` / `VM.system_properties` | Effective JVM flags (`-all` includes defaults) and Java system properties |
| **Profiling** | `jcmd <pid> JFR.start duration=60s filename=/tmp/rec.jfr` | Low-overhead (~1%) Java Flight Recorder capture of CPU, allocations, locks, and GC pauses |

### 2.4 `jstack` — Thread Dumps & Lock Analysis

* **OpenJDK source**: `src/jdk.jcmd/share/classes/sun/tools/jstack/JStack.java`, handled in HotSpot by `attachListener.cpp` (`"threaddump"` -> `thread_dump` -> `VM_PrintThreads` & `VM_FindDeadlocks`).
* **Interface (Attach API -> `threaddump`)**: Sends the `"threaddump"` attach operation over `/tmp/.java_pid<pid>`. HotSpot pauses briefly at a safepoint, walks all Java threads, detects monitor/synchronizer deadlocks, and streams back each thread's state (`RUNNABLE`, `BLOCKED`, `WAITING`, `TIMED_WAITING`), OS native thread ID (`nid`), stack frames, and held/awaited locks.

| Command | What It Prints |
|---------|----------------|
| `jstack <pid>` | Stack trace, state, and OS native thread ID (`nid`) of every Java thread |
| `jstack -l <pid>` | Same dump plus `java.util.concurrent` ownable synchronizers (`ReentrantLock`, `Semaphore`) |
| `jstack -e <pid>` | Extended thread info (allocated bytes, elapsed CPU time) |

**Pinpointing a high-CPU thread:** Find the busiest thread via `top -H -p 4120` (e.g., TID `4185`), convert it to hex (`printf '%x\n' 4185` -> `0x1059`), and search for `nid=0x1059` in `jstack -l 4120` to identify the exact Java stack burning CPU.

### 2.5 `jmap` — Heap Histograms & HPROF Dumps

* **OpenJDK source**: `src/jdk.jcmd/share/classes/sun/tools/jmap/JMap.java`, handled in HotSpot by `attachListener.cpp` (`"inspectheap"` -> `heap_inspection`, `"dumpheap"` -> `dump_heap`).
* **Interface (Attach API -> `inspectheap` / `dumpheap`)**: Sends legacy `"inspectheap"` or `"dumpheap"` operations over `/tmp/.java_pid<pid>` (triggering the same safepoint heap walk/dump inside HotSpot as `jcmd`), while `-finalizerinfo` and `-clstats` directly forward to `"jcmd"` (`GC.finalizer_info` and `VM.classloader_stats`). Unlike `jcmd`, `jmap` defaults to `all` (keeping unreachable garbage) unless `:live` is specified.

| Command | What It Prints |
|---------|----------------|
| `jmap -histo <pid>` | Class histogram including unreachable objects (`all` is the default) |
| `jmap -histo:live,file=<file> <pid>` | Class histogram after a Full GC, written to `<file>` |
| `jmap -dump:live,format=b,gz=1,file=<file> <pid>` | Gzipped HPROF heap dump of reachable objects after a Full GC |
| `jmap -finalizerinfo <pid>` | Instances waiting for finalization (forwards to `GC.finalizer_info`) |
| `jmap -clstats <pid>` | Classloader statistics (forwards to `VM.classloader_stats`) |

> **Shallow size vs. retained size:** Histograms (`jmap -histo:live` or `jcmd GC.class_histogram`) report **shallow size**—each object's own header and fields—so `[B` (`byte[]`) and the `Session` object referencing it appear on separate rows. To find *what retains* them (the **dominator tree** and **retained size**), capture an HPROF dump and analyze it in Eclipse MAT or VisualVM.

### 2.6 `jinfo` — Runtime Flags & System Properties

* **OpenJDK source**: `src/jdk.jcmd/share/classes/sun/tools/jinfo/JInfo.java`, handled in HotSpot by `attachListener.cpp` (`"printflag"` -> `print_flag`, `"setflag"` -> `set_flag`) and `jcmd` (`VM.flags`, `VM.system_properties`).
* **Interface (Attach API -> `printflag` / `setflag`)**: Queries or updates JVM flags over `/tmp/.java_pid<pid>` with **no safepoint**. Flags marked `manageable` in HotSpot (such as `HeapDumpOnOutOfMemoryError`, `HeapDumpPath`, or `PrintGCDetails`) can be toggled **live without restarting the service**.

| Command | What It Does |
|---------|--------------|
| `jinfo -flags <pid>` | Prints effective JVM flags |
| `jinfo -sysprops <pid>` | Prints Java system properties (`System.getProperties()`) |
| `jinfo -flag <name> <pid>` | Prints the current value of one specific JVM flag (e.g., `MaxHeapSize`) |
| `jinfo -flag +HeapDumpOnOutOfMemoryError <pid>` | Enables a manageable flag on a live JVM (`-` disables, `=value` sets a value) |

### 2.7 `jhsdb` — Out-of-Process Inspection (Hung JVMs & Core Dumps)

* **OpenJDK source**: `src/jdk.hotspot.agent/share/classes/sun/jvm/hotspot/SALauncher.java` + `src/jdk.hotspot.agent/linux/native/libsaproc/ps_proc.c`, reading HotSpot's `gHotSpotVMStructs` (`src/hotspot/share/runtime/vmStructs.cpp`).
* **Interface (Serviceability Agent / `ptrace`)**: Attaches from outside the JVM via `ptrace(PTRACE_ATTACH)`, pauses the OS process, reads `/proc/<pid>/mem`, and decodes HotSpot structs externally. Use `jhsdb` when a JVM is **hung and cannot reach a safepoint** (so `jcmd`/`jstack`/`jmap` block indefinitely) or for post-mortem analysis of a **core dump** (`--exe <java> --core <core>`). Heap dumps taken this way include unreachable objects since no GC runs.

| Command | Scope | What It Does |
|---------|-------|--------------|
| `jhsdb jstack --pid <pid>` | Threads | Java thread dump (add `--mixed` for C/C++ native frames) |
| `jhsdb jmap --heap --pid <pid>` | Heap | Heap configuration and per-generation occupancy summary |
| `jhsdb jmap --histo --pid <pid>` | Heap | Class histogram at the frozen point (includes unreachable objects) |
| `jhsdb jmap --binaryheap --dumpfile <file> --pid <pid>` | Heap | HPROF heap dump (`--gz <1..9>` compresses) |
| `jhsdb jmap --clstats --pid <pid>` | Metaspace | Classloader statistics |
| `jhsdb jinfo --pid <pid>` | Config | JVM flags and system properties |

---

## 3. Practical Playbook: Choosing the Right Workflow

### 1. Suspected Java Heap Leak

```text
1. jps -lvm                                          # Find PID (e.g., 4120) and heap flags
2. jstat -gcutil 4120 5000 6                         # Confirm Old % climbs and survives Full GC
3. jcmd 4120 GC.class_histogram                      # Baseline live class counts (after Full GC)
   ... wait for traffic ...
4. jcmd 4120 GC.class_histogram                      # Compare: classes that doubled are leaking
5. jcmd 4120 GC.finalizer_info                       # Rule out finalizer-queue retention
6. jcmd 4120 GC.heap_dump -gz=1 /tmp/heap.hprof.gz   # Open in MAT to find the dominator (e.g., SessionCache)
```

### 2. Process RSS Growing While Java Heap Is Flat (Native Memory Leak)

`GC.heap_info` only measures the Java heap—not Metaspace, thread stacks, code cache, or direct `ByteBuffer`s. Start the JVM with `-XX:NativeMemoryTracking=summary` (or `detail`), then diff native categories:

```text
1. jcmd 4120 VM.native_memory baseline               # Record baseline
   ... wait for RSS growth ...
2. jcmd 4120 VM.native_memory summary.diff scale=MB  # Spot growing category (Class / Thread / Code / Internal)
3. jcmd 4120 VM.metaspace basic                      # Check Metaspace without a safepoint
4. jcmd 4120 VM.classloader_stats                    # Pinpoint leaking classloaders
```

### 3. High CPU, Latency Spikes, or Deadlocks

```text
1. top -H -p 4120                                    # Identify hot OS thread TID -> hex nid
2. jstack -l 4120                                    # Match nid=0x... or inspect deadlock report
3. jcmd 4120 JFR.start duration=60s filename=/tmp/cpu.jfr  # Continuous low-overhead CPU/lock profile
```

### 4. Hung JVM (Safepoint Never Returns) or Core Dump

```text
1. jhsdb jstack --mixed --pid 4120                   # Inspect Java + native stacks without needing a safepoint
2. jhsdb jmap --binaryheap --dumpfile /tmp/heap.hprof --pid 4120
3. jhsdb jstack --exe /path/to/java --core /path/to/core   # Post-mortem analysis of a crashed JVM
```

---

## 4. References

- [jps](https://docs.oracle.com/en/java/javase/22/docs/specs/man/jps.html)
- [jstat](https://docs.oracle.com/en/java/javase/22/docs/specs/man/jstat.html)
- [jcmd](https://docs.oracle.com/en/java/javase/22/docs/specs/man/jcmd.html)
- [jstack](https://docs.oracle.com/en/java/javase/22/docs/specs/man/jstack.html)
- [jmap](https://docs.oracle.com/en/java/javase/22/docs/specs/man/jmap.html)
- [jinfo](https://docs.oracle.com/en/java/javase/22/docs/specs/man/jinfo.html)
- [jhsdb](https://docs.oracle.com/en/java/javase/22/docs/specs/man/jhsdb.html)
- [Native Memory Tracking](https://docs.oracle.com/en/java/javase/22/vm/native-memory-tracking.html)
