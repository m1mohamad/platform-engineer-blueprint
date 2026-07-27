# What Actually Happens During a Build?

A build is the repeatable pipeline that turns source code and dependency definitions into something a team can test, store, publish, or deploy. Commands such as `go build`, `mvn package`, `npm run build`, `cargo build`, and `dotnet publish` look different, but they all coordinate the same core idea: transform developer-authored inputs into trusted outputs.

This lesson explains what happens inside that transformation. It stays technology-neutral so the mental model works across languages, package managers, CI systems, and deployment platforms.

The build stage appears in the [System Map](../SYSTEM-MAP.md) between CI and artifacts. CI decides whether the work should run automatically. The build creates the output. The artifact repository stores that output so later systems can test, scan, promote, and deploy it.

## Learning Objectives

After this lesson, you should be able to:

- Explain what happens internally during a build.
- Explain why the build process exists.
- Describe the major stages of a build pipeline.
- Explain how dependencies are resolved.
- Explain what compilation means at a practical level.
- Explain what linking is and why it exists.
- Explain what packaging does.
- Define a build artifact.
- Explain why reproducible builds matter.

## Why this matters

A build is one of the first places where source code becomes operational reality. If the build is unclear, slow, insecure, or inconsistent, every later delivery stage inherits that uncertainty.

Platform engineers care about build systems because build behavior affects:

- Developer feedback speed.
- CI/CD reliability.
- Artifact quality.
- Dependency security.
- Release traceability.
- Incident investigation.
- Compliance and audit evidence.

A production deployment should not depend on someone remembering manual steps on a laptop. The build process exists to make the transformation from repository to artifact explicit, repeatable, and automatable.

## Mental model

The simplest mental model is:

> Key idea: a build is a pipeline that reads source code, resolves dependencies, transforms code, packages the result, and produces an immutable artifact.

A build has inputs, stages, and outputs.

| Area | Examples | Why it matters |
| --- | --- | --- |
| Inputs | Source files, dependency manifests, lockfiles, build scripts, tool versions, environment variables | Define what the build is allowed to use |
| Stages | Read, resolve, compile, link, package, record metadata | Turn inputs into a usable output |
| Outputs | Binary, JAR, wheel, archive, executable, container image, checksum, SBOM, provenance | Become the units that downstream systems trust |

Not every language uses every stage in the same way. A JavaScript frontend build may bundle and minify assets without producing native machine code. A Go build commonly compiles and links into a binary. A Java build commonly compiles to bytecode and packages a JAR. The conceptual pipeline still holds.

## Where It Fits

In the [System Map](../SYSTEM-MAP.md), the build stage sits after source control and CI validation, and before artifacts, container images, registries, and deployment.

The build connects the developer world to software delivery:

1. Developers edit source code.
2. Git records the change.
3. CI runs checks and starts the build.
4. The build produces an artifact.
5. The artifact is stored, scanned, promoted, and deployed.

This lesson belongs to Layer 0 because every later platform topic depends on this foundation. CI/CD, containers, Kubernetes, artifact repositories, supply chain security, and deployment automation all assume you understand what a build produces and why that output should be trusted.

## Deep Dive

Think of the build process as a pipeline. Each stage narrows uncertainty and moves the application closer to a deployable form.

## 1. Read Source Code

The first thing a build tool does is read the project files it has been asked to process. These files may include application code, tests, configuration, static assets, generated-code definitions, dependency manifests, and build instructions.

Reading source code is not the same as casually opening a text file. Build tools need to understand structure.

### Parsing

Parsing means reading text and organizing it according to the rules of the language or file format. A parser answers questions such as:

- Is this file shaped like valid code?
- Where does this function, class, module, package, or block begin and end?
- Which symbols, imports, or declarations appear in the file?
- Does the structure match what the language expects?

For a human, source code looks like text. For a compiler, interpreter, bundler, or build tool, that text becomes structured information.

### Syntax checking

Syntax checking verifies that the code follows the grammar of the language. Missing braces, invalid indentation, malformed imports, unclosed strings, invalid XML, broken JSON, and misspelled keywords are examples of syntax-level problems.

Syntax checking does not prove the program is correct. It only confirms that the tool can understand the shape of the code well enough to continue.

## 2. Resolve Dependencies

Most software depends on code written outside the current repository. A build therefore needs to determine exactly which external packages are required.

A package manager helps declare, resolve, download, cache, and verify dependencies. Common examples include:

- `pip` for Python packages.
- `npm` for JavaScript packages.
- Maven for Java packages.
- Go Modules for Go packages.

### Dependency resolution

Dependency resolution means calculating the complete set of packages required by the application. This includes direct dependencies and transitive dependencies.

- A direct dependency is one your project declares explicitly.
- A transitive dependency is required by one of your dependencies.

For example, your project may depend on a web framework. That framework may depend on a routing library, logging library, template engine, or HTTP utility. The build has to resolve the whole dependency graph, not just the packages you typed into a manifest.

### Version locking

Version locking records exact versions so the same input can produce the same dependency set later. Lockfiles and resolved dependency metadata reduce surprises.

Without version locking, the same command can produce different results on Monday and Friday if a package publisher releases a new version, removes a version, changes metadata, or if a dependency range resolves differently.

### Downloading libraries

If required packages are not already available, the package manager downloads them from a package registry, internal mirror, proxy, or source repository. In mature organizations, downloads are often controlled through internal repositories so teams can apply security scanning, license review, caching, and availability controls.

### Local caches

Package managers commonly use local caches to avoid downloading the same package repeatedly. CI platforms may also cache dependency directories between builds.

Caching improves speed and reliability, but it must be managed carefully. A cache should accelerate a correct build, not hide missing dependencies or create different results between machines.

## 3. Compile When Applicable

Compilation means translating source code into another form before execution. That output may be native machine code, bytecode for a virtual machine, intermediate representation, generated JavaScript, optimized assets, or another build output.

Not every build performs traditional native compilation. Still, many build tools perform transformations that are compilation-like: they read structured input, validate it, optimize it, and emit another form.

### Lexical analysis

Lexical analysis breaks source text into meaningful pieces called tokens. Tokens are things like keywords, names, numbers, operators, strings, and punctuation.

A simple way to think about it: before a tool can understand a sentence, it needs to identify the words and symbols in that sentence.

### Parsing and the abstract syntax tree

After tokenizing the input, the compiler parses those tokens into a structured representation. One common representation is an abstract syntax tree, often called an AST.

An AST is a tree-shaped model of what the code means structurally. It lets the tool reason about expressions, functions, imports, branches, loops, declarations, and relationships without treating the program as raw text.

### Optimization

Optimization improves the generated output while preserving intended behavior. A compiler or bundler might remove unreachable code, simplify expressions, inline small functions, reduce repeated work, minify files, or choose more efficient instructions.

Optimization is not magic. It is a set of tradeoffs between speed, size, debug visibility, build time, and runtime behavior.

### Machine code generation

For languages that compile to native executables, the compiler eventually emits machine code or object files for a specific operating system and CPU architecture. Machine code is much closer to what the processor can execute than the original source code.

Other ecosystems emit bytecode, bundled assets, or intermediate forms that are executed by a runtime. The durable concept is translation: the build turns human-authored source into a form the runtime environment can use.

## 4. Link

Linking combines compiled pieces and libraries into a final executable or library form.

Large programs are usually not compiled as one giant file. They are split into modules, packages, crates, classes, or source files. Compilation may produce object files or intermediate outputs. Linking connects those pieces so references between them can be resolved.

### Object files

An object file is a compiled piece of a program that is not necessarily complete by itself. It may contain machine code plus unresolved references to functions, variables, or symbols defined elsewhere.

### Static libraries

A static library is copied into the final output during linking. The resulting executable may be more self-contained because the library code becomes part of the artifact.

Static linking can simplify deployment, but it may increase artifact size and require rebuilding when a library changes.

### Dynamic libraries

A dynamic library is loaded separately at runtime. The final executable refers to the library instead of embedding all of it.

Dynamic linking can reduce duplication and allow shared updates, but it introduces runtime dependency concerns. The correct library version must exist in the runtime environment.

### Why linking exists

Linking exists because software is modular. Developers want to split code into reusable pieces, compile pieces independently, and use libraries without pasting all source code into one file. The linker connects those pieces into something the runtime can execute or load.

## 5. Package

Packaging arranges the build output into a format that another tool, runtime, repository, or deployment system understands.

Common package forms include:

- JAR: A Java archive that usually contains compiled bytecode, resources, and metadata.
- Binary: A native executable built for a target operating system and architecture.
- Wheel: A Python package format used for distribution and installation.
- Executable: A file or bundle that can be started by users, scripts, services, or deployment systems.
- Container image: A filesystem and metadata bundle for running an application in a container runtime. This is only a preview here; container images are covered later in the Blueprint.

Packaging may also include generated files, static assets, manifests, configuration templates, license files, dependency metadata, checksums, or signatures.

The goal of packaging is consistency. Downstream systems should not need to guess which files belong together.

## 6. Produce an Artifact

An artifact is the immutable output of a build. It is the thing that can be stored, tested, scanned, versioned, promoted, or deployed.

Good artifacts are treated as records, not temporary files.

### Immutable outputs

Immutable means the artifact should not change after it is created. If the code, dependencies, toolchain, or configuration changes, the build should produce a new artifact with a new identity.

Mutating artifacts after tests have passed weakens trust. Teams can no longer confidently say that the thing deployed is the same thing that was validated.

### Versioning

Artifacts need names and versions. A version may include a semantic version, build number, Git commit SHA, branch name, timestamp, or release channel. The exact scheme varies, but the goal is the same: humans and systems need to identify what the artifact represents.

### Checksums

A checksum or digest is a fingerprint of artifact content. If the content changes, the checksum changes. Checksums help detect corruption, accidental mutation, and tampering.

### Signing

Signing attaches cryptographic evidence that a trusted identity produced or approved an artifact. Signing does not prove the software has no bugs, but it helps answer whether the artifact came from an expected build process.

### Storage

Artifacts are usually stored in artifact repositories, package registries, object storage, or container registries. Storage systems provide retention, access control, audit logs, metadata, scanning, replication, and promotion workflows.

## 7. Build Complete

When the build completes successfully, the application is ready for downstream delivery work.

The artifact may now be used for:

- Testing.
- Publishing.
- Deployment.
- CI/CD promotion.
- Security scanning.
- Release approval.
- Rollback planning.

A completed build does not mean the application is safe for production. It means the repository has been transformed into a concrete output that later systems can evaluate and move through the delivery path.

## Visual Diagram

The diagram below shows the build process as a pipeline from developer work to deployment.

```mermaid
flowchart TD
    Developer[Developer]
    SourceCode[Source Code]
    DependencyResolution[Dependency Resolution]
    Compilation[Compilation]
    Linking[Linking]
    Packaging[Packaging]
    Artifact[Artifact]
    Repository[Artifact Repository]
    Deployment[Deployment]

    Developer --> SourceCode --> DependencyResolution --> Compilation --> Linking --> Packaging --> Artifact --> Repository --> Deployment
```

The same diagram is available as a standalone Mermaid file at [`../../diagrams/03-build-process.mmd`](../../diagrams/03-build-process.mmd).

## Practical Example

Imagine a developer opens a pull request for a service. CI starts a build job.

1. The build reads the repository and discovers the project definition.
2. The package manager reads dependency manifests and lockfiles.
3. Missing dependencies are downloaded from approved registries or restored from cache.
4. The compiler or build tool checks syntax and transforms source files.
5. Compiled pieces and libraries are linked when the ecosystem requires it.
6. The output is packaged as a binary, JAR, wheel, executable bundle, or image.
7. The build attaches metadata such as commit SHA, version, checksum, SBOM, and provenance.
8. The artifact is uploaded to a repository.
9. Later stages test, scan, promote, and deploy that exact artifact.

The command may be short, but it triggers a chain of decisions that determines what the organization will trust.

## Platform Engineering Perspective

Platform engineers treat builds as both a developer-experience surface and a software supply chain control point.

### Deterministic builds

A deterministic build produces the same output when given the same inputs. Determinism requires controlled source input, pinned dependencies, stable tool versions, predictable environment settings, and careful handling of timestamps or generated content.

### Reproducibility

A reproducible build can be repeated later, often on a different machine, and still produce the same result or a verifiably equivalent result. Reproducibility supports debugging, compliance, disaster recovery, and incident investigation.

### Caching

Caching can make builds dramatically faster by reusing dependency downloads, compiled layers, generated files, or intermediate outputs. Platform teams design caching so it improves feedback without breaking correctness.

### Artifact repositories

Artifact repositories store build outputs with identity, metadata, access control, retention, and auditability. They let teams promote known artifacts instead of rebuilding separately for every environment.

### Software supply chain

The build pipeline is part of the software supply chain. Source code, dependencies, build tools, CI workers, secrets, package registries, and artifact repositories can all become attack paths if not managed carefully.

### Build security

Secure builds limit write access, isolate untrusted code, protect credentials, verify downloaded dependencies, restrict publishing permissions, and record what happened. The goal is not only to build software, but to build software that downstream systems can trust.

### SBOM

A software bill of materials, or SBOM, lists the components included in an artifact. SBOMs help teams answer which dependencies are present, which versions are affected by vulnerabilities, and which systems may need remediation.

### Provenance

Provenance describes where an artifact came from and how it was produced. Strong provenance can include the source repository, commit, build workflow, builder identity, dependency set, timestamps, and signatures.

## Common Mistakes

- Treating a build as only compilation.
  - Many builds also resolve dependencies, generate files, bundle assets, package outputs, and attach metadata.
- Ignoring lockfiles.
  - Without locked versions, dependency resolution can change over time and produce unexpected artifacts.
- Rebuilding separately for each environment.
  - Rebuilding can change the output. Promoting the same tested artifact preserves identity.
- Trusting caches blindly.
  - A cache should speed up valid work, not become a hidden source of stale or incorrect dependencies.
- Publishing artifacts without metadata.
  - An artifact without version, source commit, checksum, SBOM, or provenance is difficult to audit or investigate.
- Assuming a successful build means production readiness.
  - A build only proves that an output was produced. Testing, scanning, approval, and deployment controls still matter.

## Production Reality

In production organizations, builds run under real constraints.

Build systems must be fast enough that developers use them, stable enough that teams trust them, secure enough that attackers cannot easily poison artifacts, and transparent enough that incidents can be investigated.

As organizations grow, platform teams commonly standardize:

- Build images and tool versions.
- Dependency mirrors and internal package repositories.
- Shared CI templates.
- Remote caches.
- Artifact naming and retention rules.
- Signing and provenance requirements.
- SBOM generation.
- Vulnerability and license scanning.
- Promotion policies between environments.

The goal is not to remove all team flexibility. The goal is to make the safe path easy and the risky path visible.

## Engineering Story

A team reports that a service works in staging but fails after production deployment. At first, everyone assumes the deployment system is broken.

A platform engineer investigates and discovers that staging and production each rebuild the service from the same Git commit. The production rebuild happened later, after a transitive dependency released a new version. The source commit was identical, but the dependency graph was not.

The fix is not only to pin the dependency. The platform team changes the delivery workflow so CI builds one artifact, records its dependency set, generates a checksum and SBOM, stores it in an artifact repository, and promotes that same artifact through staging and production.

After the change, teams can answer a much better question: not just "which commit is deployed?" but "which exact artifact, built by which workflow, with which dependencies, is deployed?"

## Interview Questions

For deeper interview practice, see [`../../interview/03-build-process.md`](../../interview/03-build-process.md).

- What happens when a developer runs a build command?
- Why does a build process exist?
- What does dependency resolution do?
- What is the difference between a direct and transitive dependency?
- Why do lockfiles matter?
- What does compilation mean?
- What is an abstract syntax tree?
- What is linking?
- What is the difference between static and dynamic linking?
- What does packaging do?
- What is an artifact?
- Why should artifacts be immutable?
- Why do checksums and signing matter?
- Why are reproducible builds important for platform engineering?
- How do SBOMs and provenance support software supply chain security?

## Key Takeaways

- A build is a pipeline, not just a command.
- The pipeline reads source code, resolves dependencies, transforms code, links pieces when needed, packages output, and produces an artifact.
- Dependency resolution determines the full set of external code used by the build.
- Compilation translates source into another form that a machine or runtime can use.
- Linking connects compiled pieces and libraries.
- Packaging creates a format that downstream systems understand.
- Artifacts should be immutable, versioned, checksummed, stored, and traceable.
- Reproducible builds make CI/CD safer, debugging easier, and supply chain evidence stronger.

## Summary

A build turns source code and dependency definitions into a concrete artifact. Internally, it may parse files, check syntax, resolve dependencies, compile, link, package, attach metadata, and publish the result to a repository.

This lesson forms the conceptual bridge between software development and CI/CD. The next lesson is: **What Exactly Is an Artifact?**

## Further Reading

- [System Map](../SYSTEM-MAP.md)
- [Blueprint v0.1](../BLUEPRINT-v0.1.md)
- [Layer 0 learning path](LEARNING-PATH.md)
- [Layer 0 lesson roadmap](LESSONS.md)
- [Layer 0 resources](RESOURCES.md)
