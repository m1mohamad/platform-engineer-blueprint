# How Developers Build Software

A developer does not usually write code and hand that exact text to a production server. The code a human edits must normally be checked, translated, assembled, packaged, and stored before it becomes something a runtime environment can execute or deploy.

This lesson explains the path from source code to artifact. It focuses on the mental model, not language-specific syntax. The same pattern appears throughout the [System Map](../SYSTEM-MAP.md): a developer creates source code, CI validates it, a build creates artifacts, and deployment systems release those artifacts into production.

## Learning Objectives

After this lesson, you should be able to:

- Explain what source code is.
- Explain why source code usually cannot execute directly.
- Describe the difference between source code and executable code.
- Explain why build systems exist.
- Describe what compiling means.
- Describe what interpreting means.
- Explain what dependencies are.
- Explain why artifacts exist.
- Connect developer builds to CI/CD, containers, and Kubernetes.

## Why this matters

Platform engineers spend a large amount of time near the boundary between application teams and delivery systems. They help teams answer practical questions:

- How does a repository become a deployable thing?
- Which tools must run before a change is trusted?
- Where are build outputs stored?
- Can the same commit produce the same artifact tomorrow?
- Which dependencies entered the system?
- Which artifact is running in production right now?

If you cannot reason about the developer workflow, CI/CD looks like a collection of random YAML files. If you can reason about source code, builds, dependencies, artifacts, and deployment, CI/CD becomes a repeatable chain of evidence.

## Mental model

The simplest mental model is:

> Key idea: developers write source code, build systems turn it into artifacts, and deployment systems run or release those artifacts.

A build is not just a command. It is a controlled transformation. The input is usually source code plus dependency definitions, configuration, tool versions, and metadata. The output is an artifact that can be tested, stored, scanned, promoted, and deployed.

| Concept | Human-friendly form | Machine or delivery form |
| --- | --- | --- |
| Source code | Files developers read and change | Input to tools |
| Programming language | Rules for expressing behavior | Parsed by compiler, interpreter, or runtime |
| Build | Translation and packaging process | Repeatable output creation |
| Dependency | External code or package | Downloaded, resolved, pinned, cached, and scanned |
| Artifact | Build output | Executable, package, archive, image, or release bundle |
| Deployment | Release action | Artifact is placed into an environment |

## 1. Source Code

Source code is the human-readable representation of software behavior. It includes the files developers write and review: application logic, tests, configuration, scripts, documentation, infrastructure definitions, and metadata.

Source code is written for two audiences:

- Humans who need to understand, review, debug, and change the system.
- Tools that need to parse, validate, translate, package, or execute the instructions.

Source code is usually not the final thing that runs in production. A server, browser, virtual machine, operating system, or language runtime needs executable instructions, bytecode, packaged files, or an image with the required runtime environment. That is why the source code must move through a build or execution process.

## 2. Programming Languages

A programming language gives developers a structured way to describe behavior. Different languages exist because different systems have different needs: performance, safety, portability, ecosystem, readability, startup time, memory usage, developer productivity, runtime support, or integration with existing systems.

### High-level and low-level languages

High-level languages let developers express ideas closer to human concepts such as web requests, objects, data structures, files, tests, and business rules. Python, Java, JavaScript, and Go are commonly treated as higher-level languages because they hide many machine details.

Low-level languages expose more control over memory, CPU behavior, and operating system interfaces. C is a classic example. This control can improve performance and enable systems programming, but it also makes the developer responsible for more details.

High-level and low-level are not insults or rankings. They describe how far the language is from the machine details that eventually execute the program.

### Compiled and interpreted languages

A compiled language is commonly translated before execution into another form, such as a native executable or bytecode. Go and C are often compiled into native binaries. Java is commonly compiled into bytecode that runs on the Java Virtual Machine.

An interpreted language is commonly executed by another program called an interpreter or runtime. Python source code is typically run by the Python interpreter. JavaScript is commonly executed by a browser engine or a server-side runtime such as Node.js.

The real world has hybrids. Java uses compilation and a virtual machine. JavaScript engines can interpret code and also compile hot paths just in time. Python can create bytecode caches. The important mental model is that source code must eventually be transformed into operations the machine can perform.

### Examples

| Language | Common execution model | Typical artifact or runtime form |
| --- | --- | --- |
| Go | Compiled | Native binary |
| Python | Interpreted by a runtime | Source package, wheel, or application bundle |
| Java | Compiled to bytecode | JAR or WAR run by a JVM |
| JavaScript | Interpreted and often just-in-time compiled by a runtime | Bundled files or server package |
| C | Compiled | Native executable or library |

## 3. Build

Building software means preparing source code for execution, testing, packaging, or deployment. A build may compile code, copy files, resolve dependencies, run generators, bundle assets, create metadata, run tests, produce checksums, or package the output.

Common examples include:

- `go build`
- `mvn package`
- `npm build`
- `cargo build`
- `dotnet publish`

The details differ, but the purpose is similar: turn a repository into a reliable output. A build system standardizes that transformation so developers and CI systems do not rely on manual steps.

Build systems exist because modern applications are rarely a single file. They often include many source files, tests, generated code, static assets, dependencies, configuration, version metadata, and packaging rules. The build system defines how those pieces become a usable result.

## 4. Dependencies

A dependency is external code or data that an application relies on. Developers use dependencies because they should not rewrite every function, framework, protocol client, test library, logging library, parser, database driver, or security component themselves.

Dependencies speed up development, but they introduce responsibility. A dependency may have bugs, vulnerabilities, license constraints, version conflicts, abandoned maintenance, or behavior changes.

Package managers help teams declare, download, resolve, and update dependencies. Examples include npm for JavaScript, pip for Python, Maven for Java, Cargo for Rust, NuGet for .NET, and Go modules for Go.

A mature build process records exact dependency versions so a build can be repeated. Without version control for dependencies, the same source code may produce different results on different machines or different days.

## 5. Artifact

An artifact is the output of a build process. It is the thing a team stores, tests, scans, promotes, or deploys.

Examples include:

- An executable file.
- A Java JAR file.
- A Python wheel.
- A native binary.
- A compressed release archive.
- A container image, which will be explained in more detail later in the Blueprint.

Artifacts exist because delivery systems need stable units. Instead of rebuilding the application separately in every environment, teams build once, attach metadata, store the result, and promote that exact output through testing, staging, and production.

## 6. Why Platform Engineers Care

In the [System Map](../SYSTEM-MAP.md), CI sits between source code and build outputs, while artifacts sit between builds and deployment. Platform engineers care because this part of the system determines whether software delivery is repeatable, auditable, secure, and fast.

CI exists to automate checks that humans want applied consistently. It can run tests, linting, security scans, dependency checks, build steps, and policy validation. CI does not make software correct by itself, but it creates fast and repeatable feedback.

Build reproducibility matters because teams need confidence that the same commit and dependency set produce the same result. If two developers or two CI runners produce different artifacts from the same source, debugging and auditing become much harder.

Artifacts are promoted instead of rebuilt because promotion preserves identity. The artifact that passed tests should be the artifact that reaches production. Rebuilding in each environment can accidentally introduce different dependencies, tool versions, timestamps, base images, or configuration.

This lesson connects directly to the next lesson: once you understand that a build transforms source code into an artifact, the next question is what actually happens inside that build.

## Visual diagrams

The first diagram shows the developer workflow from code to deployment.

```mermaid
flowchart TD
    Developer[Developer]
    SourceCode[Source Code]
    Build[Build]
    Artifact[Artifact]
    Deploy[Deploy]

    Developer --> SourceCode --> Build --> Artifact --> Deploy
```

The second diagram compares compiled and interpreted language workflows.

```mermaid
flowchart LR
    subgraph Compiled[Compiled Languages]
        CompiledSource[Source Code]
        Compiler[Compiler]
        Executable[Executable / Bytecode]
        RunCompiled[Run]
        CompiledSource --> Compiler --> Executable --> RunCompiled
    end

    subgraph Interpreted[Interpreted Languages]
        InterpretedSource[Source Code]
        Interpreter[Interpreter / Runtime]
        RunInterpreted[Run]
        InterpretedSource --> Interpreter --> RunInterpreted
    end
```

The same diagrams are available as a standalone Mermaid file at [`../../diagrams/02-developer-workflow.mmd`](../../diagrams/02-developer-workflow.mmd).

## Platform engineer perspective

A platform engineer should care about the build path as a product surface for developers and as a control point for reliability and security.

- Reproducible builds: The same inputs should create the same outputs. This requires pinned dependencies, controlled tool versions, consistent environments, and clear build definitions.
- Build speed: Slow feedback changes developer behavior. If builds take too long, teams may batch risky changes, skip local validation, or distrust CI.
- Dependency management: Platform teams need standards for dependency updates, vulnerability handling, internal package mirrors, lockfiles, license review, and ownership.
- Artifact storage: Artifacts need durable storage, access control, retention policies, versioning, scanning, and clear naming.
- Traceability: Teams should be able to answer which commit, build job, dependency set, artifact digest, approval, and deployment produced a running workload.
- Supply chain: The build pipeline is part of the software supply chain. It should protect credentials, verify inputs, generate metadata, reduce tampering risk, and make provenance visible.

A good platform does not force every team to become an expert in every build tool. It provides paved roads: templates, reusable workflows, secure defaults, caching, artifact repositories, and clear documentation.

## Common misconceptions

- Source code is the same thing as the running application.
  - Source code describes behavior, but it usually needs a compiler, interpreter, runtime, package, or deployment environment before users can benefit from it.
- Compiled languages are always fast and interpreted languages are always slow.
  - Execution performance depends on many factors, including runtime design, workload, libraries, optimization, I/O, and architecture.
- A build is only compilation.
  - Builds may also package assets, resolve dependencies, generate files, run tests, create metadata, and produce release artifacts.
- Dependencies are free shortcuts.
  - Dependencies save time, but they also create security, licensing, compatibility, reliability, and maintenance obligations.
- Rebuilding in production is equivalent to promoting an artifact.
  - Rebuilding can change the output. Promoting the tested artifact preserves identity and trust.

## Interview questions

For deeper interview practice, see [`../../interview/02-how-developers-build-software.md`](../../interview/02-how-developers-build-software.md).

- What is source code?
- Why can source code usually not execute directly?
- What is the difference between source code and executable code?
- What does compiling mean?
- What does interpreting mean?
- Why do build systems exist?
- What is a dependency?
- What is a build artifact?
- Why should CI produce and store artifacts?
- Why should platform engineers care about reproducible builds and supply chain traceability?

## Summary

Developers write source code in programming languages so humans can express intended behavior. Build systems transform that source code, together with dependencies and metadata, into artifacts. Artifacts give delivery systems stable units that can be tested, scanned, stored, promoted, and deployed.

This is the foundation for CI/CD. CI validates and builds changes. CD promotes known artifacts into environments. Containers and Kubernetes later add more packaging and orchestration layers, but they still depend on the same basic workflow.

The next topic is: **What actually happens inside a build?**

## Further reading

- [System Map](../SYSTEM-MAP.md)
- [Blueprint v0.1](../BLUEPRINT-v0.1.md)
- [Layer 0 learning path](LEARNING-PATH.md)
- [Layer 0 lesson roadmap](LESSONS.md)
- [Layer 0 resources](RESOURCES.md)
