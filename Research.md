# JVM internals, execution and compilation — research landscape

Initial survey, 2026-12-04. Empty repository; provisional scope: understand and experiment with the JVM as a managed execution substrate, not merely learn Java syntax.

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

## 2. Investigation possibility landscape

| Territory | Generative question |
|---|---|
| Execution | What happens between invoking a Java method for the first time and having its optimized native code run? |
| Speculation | Why can loading a new class invalidate machine code for a method that never changed? |
| GC | How can a collector move objects while preserving all the references held by running Java threads? |
| Verification | How does the JVM reject malformed bytecode before executing it, even when it contains branches and exceptions? |
| Representation | Could a Java object allocation disappear completely from the generated machine code? |
| Interoperability | What is lost when Java bytecode is compiled ahead of time instead of profiled at runtime? |

## 3. First discriminating experiment

Implement a tiny class-file interpreter for a bounded bytecode subset and compare return values and exceptions with OpenJDK; separately inspect HotSpot compilation of a polymorphic call before and after another implementation is loaded.

## 4. How to extend this research

Start from existing functioning implementations and concrete phenomena. Follow [Operational2](https://github.com/JadanPoll/FKEN.REA_CaseStudies/blob/main/Operational2.md), [Operational2B](https://github.com/JadanPoll/FKEN.REA_CaseStudies/blob/main/Operational2B.md) and [Operation2Bminor](https://github.com/JadanPoll/FKEN.REA_CaseStudies/blob/main/Operation2Bminor.md). Record evidence, assumptions, failed alternatives and reproducible artifacts. Questions should be recognizable as belonging to this project, non-obvious and curiosity-generating; do not turn the survey into a generic topic inventory. No experiments have been executed as part of this initial survey.
