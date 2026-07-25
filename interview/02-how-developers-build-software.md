# How developers build software interview questions

These questions assess whether a candidate can explain the developer workflow from source code to build artifacts and connect that workflow to CI/CD, reproducibility, and platform engineering. They progress from junior-level fundamentals to staff-level system judgment.

## 1. Junior: What is source code?

### Expected answer

Source code is the human-readable set of files developers write to describe software behavior. It can include application code, tests, configuration, scripts, documentation, and metadata.

### Deep dive

A strong answer explains that source code is both communication between humans and input to tools. It is not necessarily the exact thing a CPU, browser, virtual machine, or server executes directly.

### Follow-up questions

- Who reads source code besides the computer?
- Why do tests and configuration often belong with source code?

### Common mistakes

- Defining source code only as syntax in one programming language.
- Ignoring tests, configuration, scripts, and documentation.

## 2. Junior: Why can source code usually not execute directly?

### Expected answer

Source code is written in a form humans can understand. It usually needs a compiler, interpreter, runtime, or build system to translate or prepare it into instructions or packages that the execution environment can run.

### Deep dive

The machine ultimately performs lower-level operations. Different languages use different paths: native compilation, bytecode and virtual machines, interpreters, just-in-time compilation, or bundled runtime assets.

### Follow-up questions

- What might happen between saving a file and running an application?
- What runtime does Python or JavaScript commonly need?

### Common mistakes

- Saying the CPU directly understands high-level source code.
- Assuming every language follows the exact same execution path.

## 3. Junior: What is the difference between source code and executable code?

### Expected answer

Source code is the human-readable input. Executable code is a machine-runnable or runtime-runnable output, such as a binary, bytecode, or packaged application form.

### Deep dive

Executable code is usually produced by a build or translation process. It may contain generated content, linked libraries, optimized instructions, metadata, or packaged runtime files that were not obvious from one source file.

### Follow-up questions

- What are examples of executable outputs?
- Why might an executable be hard for humans to review directly?

### Common mistakes

- Treating all files in a repository as deployable artifacts.
- Forgetting that some runtimes execute bytecode or bundled files rather than native binaries.

## 4. Junior to mid-level: What does compiling mean?

### Expected answer

Compiling means translating source code into another form before execution, such as native machine code or bytecode.

### Deep dive

Compilation can catch certain errors early and can optimize code. Some languages compile to native binaries, while others compile to an intermediate form used by a virtual machine. Compilation is only one part of many build processes.

### Follow-up questions

- What is a compiler responsible for?
- How is Java compilation different from C or Go compilation?

### Common mistakes

- Assuming compiling always produces one standalone binary.
- Assuming compiled languages never need runtime dependencies.

## 5. Junior to mid-level: What does interpreting mean?

### Expected answer

Interpreting means a runtime program reads and executes source code or an intermediate form while the application runs.

### Deep dive

Interpreted systems still eventually cause the machine to perform low-level operations. Many modern runtimes use hybrid approaches, including bytecode caches or just-in-time compilation.

### Follow-up questions

- What program commonly runs Python code?
- Why can interpreted languages still be used in production systems?

### Common mistakes

- Saying interpreted code is never transformed.
- Assuming interpreted automatically means unsuitable for production.

## 6. Mid-level: Why do build systems exist?

### Expected answer

Build systems define and automate the steps required to turn a repository into a reliable output. They may compile code, resolve dependencies, run tests, generate files, bundle assets, and package artifacts.

### Deep dive

Build systems reduce manual variation. They let local development and CI use the same repeatable workflow, which improves reliability, onboarding, and debugging.

### Follow-up questions

- What kinds of work can happen during a build besides compilation?
- Why should CI use the same build process developers use locally?

### Common mistakes

- Equating build systems only with compilers.
- Ignoring generated files, assets, metadata, and packaging.

## 7. Mid-level: What is a dependency?

### Expected answer

A dependency is external code or a package that an application relies on to build, test, or run.

### Deep dive

Dependencies reduce duplicated work but introduce risk. Teams must manage versions, vulnerabilities, licenses, transitive dependencies, compatibility, and availability of package sources.

### Follow-up questions

- What is a package manager?
- What is a transitive dependency?
- Why do lockfiles matter?

### Common mistakes

- Treating dependencies as harmless copy-paste replacements.
- Forgetting that build-time and runtime dependencies can differ.

## 8. Senior: What is a build artifact?

### Expected answer

A build artifact is the output of a build process that can be stored, tested, scanned, promoted, or deployed. Examples include executables, JAR files, wheels, binaries, archives, and container images.

### Deep dive

Artifacts create stable delivery units. A good artifact has identity and metadata: version, commit, build time, dependency information, checksum or digest, and provenance.

### Follow-up questions

- Why store artifacts in an artifact repository or registry?
- What metadata would you attach to an artifact?

### Common mistakes

- Thinking an artifact is only a container image.
- Ignoring metadata, immutability, and traceability.

## 9. Senior: Why should artifacts be promoted instead of rebuilt for each environment?

### Expected answer

Promotion preserves identity. The artifact that passed tests should be the same artifact that moves to staging and production. Rebuilding in each environment can accidentally change dependencies, tool versions, generated files, or packaging behavior.

### Deep dive

Promotion supports auditability, rollback, incident investigation, and compliance. Environment-specific configuration should usually be applied outside the artifact, while the artifact itself remains stable.

### Follow-up questions

- What can change if you rebuild the same commit later?
- How does artifact promotion support rollback?

### Common mistakes

- Believing the same source commit always produces the same output.
- Mixing environment-specific secrets directly into build artifacts.

## 10. Staff: What should a platform engineer care about in the build workflow?

### Expected answer

A platform engineer should care about reproducible builds, fast feedback, dependency governance, secure artifact storage, traceability from commit to production, and software supply chain risk.

### Deep dive

A staff-level answer should frame the build workflow as both an enablement surface and a control point. The platform should make the safe path easy through reusable workflows, standard build images, caching, signing, provenance, vulnerability scanning, policy checks, and clear ownership boundaries.

### Follow-up questions

- How would you measure build platform health?
- What controls reduce supply chain risk in CI?
- When should teams be allowed to customize the standard build path?

### Common mistakes

- Optimizing only for tool standardization while ignoring developer experience.
- Treating supply chain security as only vulnerability scanning.
- Ignoring traceability between source, build, artifact, deployment, and runtime.

## Staff engineer perspective

At staff level, the build workflow is an organizational trust system. It determines how quickly teams get feedback, how safely dependencies enter production, how reliably artifacts can be reproduced, and how confidently the organization can answer what is running, where it came from, and whether it should be trusted.
