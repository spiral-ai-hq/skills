---
name: jvm-profiling
description: Profiles a running JVM service to find CPU hot spots, allocation pressure, lock contention, GC pauses and memory leaks, using JDK Flight Recorder through jcmd and the jfr tool, async-profiler flame graphs, thread dumps, class histograms, heap dumps analyzed in Eclipse MAT, and GC logs, then explains the results. Use when a user reports a slow or high-CPU Java, Kotlin or Scala service, OutOfMemoryError, memory growing over time, long GC pauses, stuck threads or deadlocks, or asks how to run JFR, async-profiler, jcmd, jmap or read a flame graph or heap dump.
---

# JVM Profiling

Collects the right profile from a running JVM with low overhead and turns it into a specific finding.

## When to use

- High CPU, slow requests, rising memory, OutOfMemoryError, GC pauses, stuck or blocked threads.
- Before and after a performance fix, to prove the change.

## When not to use

- Micro-benchmarks of a single method; use JMH.
- Systems the user does not own or is not authorized to operate. Profiling attaches to processes and heap dumps copy memory.

## Before you start

- Get the Java version (`java -version` or `jcmd <pid> VM.version`) and vendor. JFR is in OpenJDK 11 and later (and backported to 8u262+). Flags and tool names below are for current JDKs; check the JDK's `jcmd` and `jfr` docs for older versions.
- Find the process: `jcmd` with no arguments lists JVMs; inside containers, run tools in the same container as the same user.
- Ask whether this is production. JFR's default settings are low overhead; heap dumps pause the JVM and can be as large as the heap. Plan disk space and a quiet window, or use a replica.
- Heap dumps and some JFR events contain application data, including personal data and secrets in memory. Keep them on the server or secure storage, restrict access, delete when done, and never upload them to third-party services.

## Workflow

### 1. Match the symptom to a tool

| Symptom | First tool |
|---|---|
| High CPU | async-profiler `cpu` or JFR `profile` settings |
| Slow but low CPU (waiting) | async-profiler `wall`, thread dumps, JFR lock and I/O events |
| GC pauses, high allocation | GC logs, async-profiler `alloc`, JFR allocation events |
| Memory growth, OOM | Class histogram over time, then heap dump |
| Hang or deadlock | Thread dumps, three taken a few seconds apart |

### 2. JDK Flight Recorder

```bash
jcmd <pid> JFR.start name=perf settings=profile duration=120s filename=/tmp/perf.jfr
jcmd <pid> JFR.check
# or dump a running recording:
jcmd <pid> JFR.dump name=perf filename=/tmp/perf.jfr
```

At startup: `-XX:StartFlightRecording=duration=120s,filename=/tmp/perf.jfr,settings=profile`.

Read it:

```bash
jfr summary /tmp/perf.jfr
jfr print --events jdk.ExecutionSample /tmp/perf.jfr | head
jfr view hot-methods /tmp/perf.jfr      # JDK 21 and later
```

Or open the file in JDK Mission Control (JMC) for method profiling, allocation, lock and GC views.

### 3. async-profiler

Download a release from the async-profiler GitHub project. Version 3 and later use the `asprof` launcher (older releases used `profiler.sh`).

```bash
asprof -d 30 -e cpu -f /tmp/cpu.html <pid>
asprof -d 30 -e alloc -f /tmp/alloc.html <pid>
asprof -d 30 -e wall -t -f /tmp/wall.html <pid>   # -t splits by thread
asprof -d 30 -e lock -f /tmp/lock.html <pid>
```

- The `cpu` event uses Linux perf events. If the kernel blocks them (`kernel.perf_event_paranoid`, common in containers), use `-e itimer` or ask the platform owner about the sysctl; do not change host settings without permission.
- Read flame graphs bottom up: width is share of samples; look for wide frames near the top that belong to application code.

### 4. Threads

```bash
jcmd <pid> Thread.print > /tmp/threads-1.txt
```

Take three, a few seconds apart. Threads in the same `BLOCKED` frame across dumps show contention; `Found one Java-level deadlock` is printed when there is one. Look at pool threads (`http-nio-*`, `ForkJoinPool`) waiting on the same resource (connection pool, lock).

### 5. Memory

```bash
jcmd <pid> GC.class_histogram > /tmp/histo-1.txt   # repeat later and compare
jcmd <pid> GC.heap_dump /tmp/heap.hprof           # live objects; triggers a full GC
```

- For OOM crashes, run with `-XX:+HeapDumpOnOutOfMemoryError -XX:HeapDumpPath=/dumps/`.
- Open the `.hprof` in Eclipse Memory Analyzer (MAT): Leak Suspects report, Dominator Tree, and Path to GC Roots for the biggest retained sets. Common leaks: unbounded caches and maps, listeners never removed, ThreadLocals in pools, classloaders after redeploy.
- Native memory growth (heap stable but process RSS grows): start with `-XX:NativeMemoryTracking=summary` and run `jcmd <pid> VM.native_memory summary`.

### 6. GC logs

`-Xlog:gc*:file=/var/log/app/gc.log:time,uptime,level,tags:filecount=5,filesize=20m`. Check pause times, frequency, and heap after GC. Rising heap-after-GC over hours points to a leak; short frequent pauses with high allocation point to allocation pressure.

## Checks

- The profile covers the slow period (load was present during the recording).
- Findings point to specific methods, classes or locks, with the share of samples or bytes.
- Before and after profiles use the same duration, event and load.
- Heap dumps and recordings are stored securely and deleted after analysis.

## Common mistakes

- Profiling an idle service.
- Reading `cpu` profiles for a problem that is waiting on I/O (use `wall`).
- Taking a heap dump of a large production heap without disk space or a maintenance window.
- Confusing shallow size with retained size in MAT.

## Output

- The commands run and where the files are.
- A short finding per problem: evidence (flame graph frame, histogram delta, dominator), cause, and suggested fix.
- A plan to verify the fix with a second profile.
