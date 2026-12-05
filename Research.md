# JVM internals, execution and compilation — research landscape

Initial survey, 2026-12-04. Scope: understand and experiment with the JVM as a managed execution substrate, not merely learn Java syntax.

## 1. Research, working implementations and knowledge ecosystems

| Source | What to investigate |
|---|---|
| [JVM specification](https://docs.oracle.com/javase/specs/) | Class files, bytecode, verification and execution semantics. |
| [OpenJDK](https://github.com/openjdk/jdk) | HotSpot implementation, GC, interpreter and compilers. |
| [Graal](https://github.com/oracle/graal) | Compiler infrastructure and managed language implementation. |
| [Jikes RVM](https://www.jikesrvm.org/) | Research virtual machine and self-hosted runtime. |
| [JMH](https://github.com/openjdk/jmh) | Benchmarking JVM behavior with warmup controls. |
| [ASM](https://asm.ow2.io/) | Bytecode reading and transformation. |
| [JITWatch](https://github.com/AdoptOpenJDK/jitwatch) | Inspect compilation decisions. |

These are research entry points, not claims that every implementation has been inspected or reproduced. Pin versions and read primary sources before relying on specific results.

## 2. Interview-derived competence landscape

Surveyed 2026-12-05. Interview collections are a discovery mechanism, not the authority on runtime behavior. Distinguish Java application interviews, performance engineering interviews and VM implementation research. The first exposes common expectations; the latter two expose mechanisms worth building and measuring.

| Resource | Evidence and use |
|---|---|
| [teamlead/java-interview-questions](https://github.com/teamlead/java-interview-questions) | README reports 1,715 questions from 600 public interview videos; inspected the inventory and its stated method. Broad Java corpus, not a representative census of VM engineers. Frequency bins are author's estimates, not independently replicated. |
| [JavaGuide JVM interview section](https://github.com/Snailclimb/JavaGuide-Interview/blob/master/docs/java/java-jvm.md) | Inspected dedicated JVM section; class files, loaders, heap, garbage collection and diagnosis. Chinese-language resource. Historical implementation claims require version checks. |
| [Core Java question bank](https://github.com/Hruday-Boppa/Core-Java-Interview-Questions-List) | Additional breadth for JVM execution and memory model; search excerpts inspected. |
| [JVM, JIT, GC and Performance](https://codeloopback.dev/articles/java-interview-jvm-gc-performance) | Inspected advanced course/question index and bytecode section. Stronger implementation-oriented and diagnostic coverage, including native memory and OS costs. |
| [Code10x JVM internals](https://code10x.in/interview/jvm-internals) | Scenario-oriented interview questions; indexed excerpts only, direct page unavailable. |
| [JVM Anatomy Quarks](https://shipilev.net/jvm/anatomy-quarks/) | Inspected index. A particularly useful independent research pattern: one precise phenomenon, benchmark, trace or observation per investigation. Not an interview bank. |
| [Java Objects Inside Out](https://shipilev.net/jvm/objects-inside-out/) | Object-layout experiments with JOL; bridge from language-level objects to implementation. |

## 3. From interview territory to investigative projects

Questions below are original research formulations inspired by the survey, not verbatim interview transcripts. Favor surprises that distinguish an actual JVM from a textbook model; distinguish JVM specification obligations, Java Memory Model obligations and HotSpot-specific choices.

| Competence exposed | Interesting JVM investigation | Concrete project / discriminating evidence |
|---|---|---|
| Class file and interpreter | How does the JVM execute a method with no named machine registers in its bytecode? How do exception tables change control flow? | A bounded class-file interpreter: constant pool, operand stack, locals, branches, calls and exception propagation. Compare against javap and OpenJDK on independently compiled programs. |
| Verification | Why can a structurally valid class file still be rejected before its first instruction executes? | Use ASM to generate valid and deliberately type-inconsistent branch merges; record VerifyError and correct execution on controls. |
| Class identity and linking | How can two classes with identical names and bytes be incompatible at runtime? | Load the same class through independent defining loaders; inspect type identity, cast failure, parent delegation, and unloading conditions. |
| Initialization and dynamic linking | Why can reading a static final constant leave its declaring class uninitialized, and how do lambdas get linked without a conventional call target? | Compare javap -v and class-loading/initialization traces; inspect invokedynamic bootstrap and call sites rather than assume all calls resolve identically. |
| Interpreter to JIT | Can a method begin as interpreted bytecode, become native code, and later return to interpreted execution? | Trace tiered compilation and on-stack replacement of a hot loop; separate compilation events from elapsed time. |
| Speculation and deoptimization | Why can loading another implementation of an interface invalidate optimized code for a caller that never changed? | Warm a monomorphic call site, introduce additional receiver types and correlate compilation/inlining/invalidation logs. Distinguish class-hierarchy assumptions from type-profile speculation. |
| Escape analysis | Can a method containing new execute without allocating an object at all? | Compare escaping and nonescaping objects in JMH, allocation profiling, and compilation evidence. Do not infer stack allocation merely from low heap allocation. |
| Representation | Why might two objects with the same fields have different footprints across VM configurations? | Use JOL to inspect headers, alignment, compressed references and field layouts; compare arrays of primitive values and references. |
| Allocation fast path | How can thousands of threads allocate objects without taking a global heap lock for every object? | Investigate thread-local allocation buffers in HotSpot, record refill behavior and allocation rates; contrast fast paths and shared allocation. |
| Reachability | How can a Java object become unreachable before its local variable goes out of scope? | Inspect liveness and reference handling; use bounded ReferenceQueue observations and reachabilityFence, not finalizer timing as a deterministic oracle. |
| Moving and concurrent GC | How can a collector relocate an object while application threads still hold references to it? | Build a small reference-graph collector visualization; study real G1/ZGC/Shenandoah barriers and logs separately. Compare pause and throughput under the same allocation workload. |
| Safepoints | Why can a JVM pause longer than expected even when the garbage collection phase itself is short? | Correlate safepoint timing and GC logs with JFR and application latency; separate time to reach a safepoint from work performed there. |
| Memory model | Why can two threads disagree about the order of ordinary field writes even if each thread executes apparently reasonable code? | Use jcstress with plain, volatile and acquire/release variants; compare observed outcomes with JMM-allowed outcomes, not a single run. |
| Virtual threads | How can the JVM represent far more concurrent tasks than OS threads? | Compare platform and virtual threads for controlled blocking workloads; inspect scheduling and allocation; pin the JDK because pinning behavior changes across versions. |
| Native boundaries | Why can a JVM process exhaust memory even though its Java heap is mostly empty? | Compare heap occupancy, native memory tracking, direct buffers, thread stacks and RSS. Keep native allocations bounded and record limitations of NMT. |
| Production diagnosis | How do you distinguish a GC bottleneck, lock contention, JIT warmup, and an I/O wait when a Java service becomes slow? | Generate four controlled workload variants; diagnose with JFR, jcmd, GC logs, async-profiler and Linux perf where available. Measure end-to-end latency and allocation, not isolated throughput alone. |

## 4. Implementations and instrumentation to study next

| Resource | Role |
|---|---|
| [JVMS (Java SE 25)](https://docs.oracle.com/javase/specs/jvms/se25/html/) | Pin the abstract class-file, instruction and verification contract; implementation details are not guaranteed. |
| [OpenJDK HotSpot source](https://github.com/openjdk/jdk/tree/master/src/hotspot/share) | Real interpreter, compiler, code cache, classfile, runtime, oops and GC implementations. Pin a release/tag before experiments. |
| [JOL](https://github.com/openjdk/jol) | Actual object layouts and footprints. |
| [jcstress](https://github.com/openjdk/jcstress) | Concurrency outcomes and memory-model experiments. |
| [JMH](https://github.com/openjdk/jmh) | Warmup, forks, benchmark isolation and measurement. |
| [JITWatch](https://github.com/AdoptOpenJDK/jitwatch) | Relate bytecode, compiler logs and generated assembly when available. |
| [async-profiler](https://github.com/async-profiler/async-profiler) | CPU, allocation and wall-clock profiling. |
| [Eclipse OpenJ9](https://github.com/eclipse-openj9/openj9) | Alternative implementation; useful for separating JVM guarantees from HotSpot choices. |
| [JVM Specification instruction set](https://docs.oracle.com/javase/specs/jvms/se25/html/jvms-6.html) | Precise semantics for differential interpreter experiments. |

## 5. Project sequence

1. **Executable bytecode microscope.** Compile a real Java class, inspect/disassemble it, execute a documented subset and step through frames, operands, branches and calls. Unsupported instructions must fail explicitly. A browser UI is useful for stepping, but do not mistake an illustrative interpreter for a full JVM.
2. **JIT microscope.** On a real pinned OpenJDK installation, run monomorphic and polymorphic workloads; inspect tiering, inlining, deoptimization and allocation effects. Use JMH when measuring performance. A local/CI trace is valid evidence; a browser visualization of a trace is not live HotSpot.
3. **Garbage collector laboratory.** Begin with an inspectable object graph and relocating collector model, then use actual HotSpot logs under representative allocation/retention workloads to discover how the real mechanisms differ.
4. **Runtime diagnostics challenge.** Build a small service with controlled memory, lock and I/O failure modes. Identify the cause from evidence before seeing the injected fault.
5. **Cross-runtime comparison.** Compare JVM bytecode, WASM and native execution on a common small workload, distinguishing validation, linking, runtime compilation and memory contracts.

Do not build all five before the first experiment provides evidence. No experiments or comprehensive JVM source audit were performed in this survey.

## 6. Initial investigation questions

| Territory | Generative question |
|---|---|
| Execution | What happens between invoking a Java method for the first time and having its optimized native code run? |
| Speculation | Why can loading a new class invalidate machine code for a method that never changed? |
| GC | How can a collector move objects while preserving all the references held by running Java threads? |
| Verification | How does the JVM reject malformed bytecode before executing it, even when it contains branches and exceptions? |
| Representation | Could a Java object allocation disappear completely from the generated machine code? |
| Interoperability | What is lost when Java bytecode is compiled ahead of time instead of profiled at runtime? |

## 7. First discriminating experiment

Implement a tiny class-file interpreter for a bounded bytecode subset and compare return values and exceptions with OpenJDK; separately inspect HotSpot compilation of a polymorphic call before and after another implementation is loaded.

## 8. How to extend this research

Start from existing functioning implementations and concrete phenomena. Follow [Operational2](https://github.com/JadanPoll/FKEN.REA_CaseStudies/blob/main/Operational2.md), [Operational2B](https://github.com/JadanPoll/FKEN.REA_CaseStudies/blob/main/Operational2B.md) and [Operation2Bminor](https://github.com/JadanPoll/FKEN.REA_CaseStudies/blob/main/Operation2Bminor.md). Record evidence, assumptions, failed alternatives and reproducible artifacts. Questions should be recognizable as belonging to this project, non-obvious and curiosity-generating; do not turn the survey into a generic topic inventory. No experiments have been executed as part of this initial survey.
