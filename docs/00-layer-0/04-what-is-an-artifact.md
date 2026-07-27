# What Is an Artifact?

An artifact is the finished output of a build process. It is the thing a delivery system can store, identify, test, scan, promote, deploy, roll back to, and audit.

This lesson builds the intuition behind artifacts. The word can sound abstract, but the idea is practical: after source code is transformed by a build, the result needs a stable identity. That stable result is the artifact.

In the [System Map](../SYSTEM-MAP.md), artifacts sit after the build stage and before container images, registries, infrastructure, deployment, and production. This position matters. Once the build produces an artifact, later systems should use that same output instead of recreating it in every environment.

## Learning Objectives

After this lesson, you should be able to:

- Explain what an artifact is.
- Explain why artifacts exist.
- Describe the difference between source code and artifacts.
- Explain why artifacts should be immutable.
- Explain why artifacts are promoted rather than rebuilt.
- Explain how artifacts enable repeatable deployments.
- Describe how artifacts fit into CI/CD.

## Why this matters

Modern software delivery depends on knowing exactly what is running in each environment. If a team cannot answer that question, releases become guesswork.

Artifacts provide that answer. They are the named, versioned, immutable outputs that connect source code to production behavior.

Platform engineers care about artifacts because they affect:

- Release traceability.
- Deployment consistency.
- Rollback reliability.
- Security scanning.
- Compliance evidence.
- Software supply chain trust.
- Developer confidence in CI/CD.

A deployment should not be a fresh experiment. It should be the controlled movement of a known artifact through a known delivery path.

## Mental model

The simplest mental model is:

> Key idea: source code is the recipe; an artifact is the packaged meal produced from that recipe by a build.

Source code is editable human-authored input. An artifact is built output. Source code says what should be built. The artifact is what the organization actually tests, stores, promotes, and deploys.

| Concept | Source code | Artifact |
| --- | --- | --- |
| Primary purpose | Define application behavior | Carry built application output through delivery |
| Typical location | Git repository | Artifact repository, package registry, image registry, release store |
| Mutability | Changes through commits | Should not change after publication |
| Main users | Developers, reviewers, build tools | CI/CD systems, scanners, deployment systems, runtime platforms |
| Identity | Commit, branch, tag, pull request | Version, build number, digest, checksum, Git SHA metadata |
| Risk if unclear | Nobody knows what changed | Nobody knows what was tested or deployed |

## Where It Fits

In the [System Map](../SYSTEM-MAP.md), the artifact stage follows build and precedes later delivery stages. That means the artifact is the bridge between creating software and operating software.

A typical flow looks like this:

1. A developer changes source code.
2. Git records and reviews the change.
3. CI runs checks.
4. The build creates an artifact.
5. The artifact is stored in a repository.
6. Deployment systems pull the artifact.
7. Production runs that artifact.

This lesson belongs in Layer 0 because artifacts are the foundation for later topics such as containers, CI/CD, GitOps, Kubernetes, cloud deployment, supply chain security, and release engineering.

## Deep Dive

## 1. Definition

An artifact is the finished output of a build process.

The build process reads source code, dependencies, configuration, assets, and build instructions. It then compiles, bundles, packages, or assembles those inputs into an output that another system can use.

That output is the artifact.

For example:

- A Java project may build a JAR file.
- A Go project may build a Linux executable.
- A Python project may build a wheel.
- A frontend project may build a directory of static files.
- A containerized service may build a container image.

The artifact is not the same thing as the source repository. The repository contains the ingredients and instructions. The artifact is the result of running the build.

### Why the word exists

The word artifact exists because software delivery needs a neutral term for many different output formats. Different ecosystems produce different things, but CI/CD systems need to treat them consistently.

Whether the output is a binary, package, archive, image, or chart, the delivery question is the same:

> Which built object are we testing, promoting, deploying, and trusting?

That object is the artifact.

## 2. Types of Artifacts

Artifacts appear in many forms. The format depends on the language, framework, runtime, and deployment target.

Common artifact examples include:

- **Executable**: A file that can be run directly by an operating system or runtime.
- **Binary**: A compiled output, often for a specific operating system and CPU architecture.
- **JAR**: A Java archive containing compiled bytecode, resources, and metadata.
- **WAR**: A web application archive commonly used for Java web applications.
- **Wheel**: A built Python package used for distribution and installation.
- **ZIP package**: A compressed bundle of application files, assets, scripts, or release contents.
- **Static website bundle**: Built HTML, CSS, JavaScript, images, and assets ready for hosting.
- **Container image**: A filesystem and metadata package used by container runtimes.
- **Helm chart**: A packaged set of Kubernetes templates and release metadata.
- **Terraform module**: A versioned infrastructure module that can be reused by other configurations.

All of these are artifacts because they are outputs that can be stored, versioned, distributed, and consumed by another system.

An artifact does not have to be executable by itself. A Helm chart does not run like a program. A Terraform module does not start a server. They are still artifacts because they are packaged delivery units with identity and lifecycle.

## 3. Artifact Lifecycle

The basic artifact lifecycle is:

```text
Source Code
↓
Build
↓
Artifact
↓
Repository
↓
Deployment
↓
Production
```

Each step reduces ambiguity.

### Source Code

Source code is the editable representation of the system. It includes application code, tests, configuration, documentation, infrastructure definitions, dependency manifests, and build instructions.

Source code belongs in Git because Git records human changes over time.

### Build

The build transforms source code into output. It may compile, test, bundle, minify, link, package, generate metadata, calculate checksums, or produce security evidence.

The build is the manufacturing step.

### Artifact

The artifact is the built output. It should have a name, version, metadata, and ideally a checksum or digest.

The artifact is the unit of delivery.

### Repository

The artifact repository stores built outputs. It makes artifacts available to CI/CD systems, scanners, deployment tools, and runtime platforms.

The repository is the warehouse.

### Deployment

Deployment pulls a selected artifact and applies it to an environment. The deployment system should not need to rebuild the application. It should only release a known artifact.

The deployment is the controlled movement of the artifact.

### Production

Production runs the artifact for real users or real business processes. If something goes wrong, teams should be able to identify exactly which artifact is running and what source, dependencies, and build process produced it.

Production is where artifact identity becomes operational evidence.

## 4. Artifact Repositories

An artifact repository stores build outputs. It is different from a source code repository.

Git stores source history. Artifact repositories store built packages and release outputs.

Common artifact repositories and registries include:

- JFrog Artifactory.
- Sonatype Nexus.
- GitHub Packages.
- Google Artifact Registry.
- Amazon ECR.
- Docker Hub.

These systems help teams answer operational questions:

- Where is the artifact stored?
- Who published it?
- Which version is approved?
- What checksum or digest identifies it?
- Has it been scanned?
- Which environments use it?
- Can deployment systems retrieve it reliably?
- Should old versions be retained or deleted?

Artifact repositories solve several practical problems.

### Distribution

Deployment systems need a reliable place to download artifacts. Copying files from laptops, CI workspaces, chat messages, or shared drives does not scale and is difficult to audit.

### Access control

Organizations need to control who can publish, delete, download, or promote artifacts. Production deployment systems should pull from trusted repositories, not arbitrary locations.

### Metadata

Repositories can store metadata such as version, checksum, digest, creation time, publisher, source commit, build URL, vulnerabilities, license data, SBOM, signatures, and provenance.

### Retention

Repositories support retention policies. Teams may keep production releases for rollback and audit while cleaning up temporary development builds.

### Availability

Internal repositories can cache external packages and reduce dependence on public registries during critical builds and deployments.

## 5. Versioning

Artifacts need stable identity. Versioning is how humans and systems distinguish one artifact from another.

A good versioning strategy lets a team answer:

- What source produced this artifact?
- When was it built?
- Which build created it?
- Is it a release, prerelease, or test build?
- Has this exact output already been tested?
- Can we deploy or roll back to it safely?

Common versioning approaches include semantic versioning, build numbers, Git SHAs, immutable tags, and release candidates.

### Semantic Versioning

Semantic Versioning uses a `MAJOR.MINOR.PATCH` pattern, such as `2.4.1`.

A simplified interpretation is:

- `MAJOR` changes may include incompatible behavior.
- `MINOR` changes add functionality in a compatible way.
- `PATCH` changes fix bugs in a compatible way.

Semantic versions are useful for human communication, release notes, compatibility expectations, and dependency management.

### Build Numbers

Build numbers identify a specific CI build or release pipeline run, such as `build-1842`.

Build numbers are useful because the same semantic version might go through multiple candidate builds before release. A build number connects an artifact to a specific automation run and logs.

### Git SHA

A Git SHA identifies the source commit used by the build. Many organizations include the full or shortened commit SHA in artifact metadata or tags.

A Git SHA is valuable for traceability, but it is not always enough by itself. The final artifact can also depend on dependency versions, build tool versions, environment variables, base images, generated files, and build-time configuration.

### Immutable Tags

A tag is immutable when it always points to the same artifact after publication.

For example, `orders-api:1.7.3` should not point to one image on Tuesday and a different image on Wednesday. If the content changes, publish a new version or tag.

Mutable tags weaken trust because teams cannot know whether the artifact they tested is still the artifact being deployed.

### Release Candidates

A release candidate is an artifact that may become a production release if it passes validation. Teams often use versions such as `1.8.0-rc.1`, `1.8.0-rc.2`, and `1.8.0-rc.3`.

Release candidates let teams test a near-final artifact before marking it as generally available.

## 6. Promotion

Promotion means moving the same artifact through environments instead of rebuilding it separately for each environment.

A mature delivery flow looks like this:

```text
Development
↓
Testing
↓
Staging
↓
Production
```

The important phrase is **the same artifact**.

The artifact that passed automated tests should be the artifact that reaches staging. The artifact approved in staging should be the artifact that reaches production.

### Why not rebuild for production?

Rebuilding for production introduces uncertainty. Even if the source code commit is the same, the new build might differ because of:

- Dependency changes.
- Base image changes.
- Build tool updates.
- Environment variables.
- Time-based generated files.
- Different operating systems or CPU architectures.
- Cache behavior.
- Network or registry availability.
- Manual configuration differences.

If production uses a newly rebuilt output, the team has not actually deployed the exact thing it tested. It has deployed a sibling artifact that may be equivalent, but that equivalence now has to be proven.

Promotion avoids that uncertainty. The team builds once, records identity and evidence, validates the output, and then moves that same output forward.

### Reproducibility and confidence

Promotion increases confidence because each environment adds evidence about the same object.

- Development proves the artifact can be created and run in an early environment.
- Testing proves it passes automated validation.
- Staging proves it behaves in a production-like setting.
- Production receives an artifact with accumulated evidence.

This is different from saying every environment is identical. Environments may differ in scale, data, network boundaries, secrets, and external integrations. The point is that the application artifact should remain stable while the deployment context changes.

## 7. Why Platform Engineers Care

Artifacts are one of the most important concepts in Platform Engineering because they are the control point between code creation and production operation.

Platform engineers design systems that make artifact creation, storage, scanning, promotion, deployment, and rollback reliable by default.

### Traceability

Traceability means being able to connect a running production workload back to its artifact, build, source commit, dependencies, approvals, and deployment event.

Without artifact traceability, incident response becomes slower because teams cannot confidently answer what changed.

### Rollbacks

A rollback is only safe when the previous artifact still exists and can be redeployed. Artifact repositories make rollback practical by retaining known-good versions.

If teams rebuild an old commit during an incident, they may not recreate the same output that previously worked.

### Supply Chain Security

Software supply chain security asks whether the organization can trust how software was built and delivered. Artifacts are central because attackers often target dependencies, build systems, package repositories, images, and deployment credentials.

Secure artifact workflows include controlled publishing, scanning, signing, provenance, access control, and audit logs.

### SBOM

An SBOM, or software bill of materials, lists components included in software. Attaching an SBOM to an artifact helps teams understand dependencies, licenses, and vulnerability exposure.

When a vulnerability is announced, teams can search artifact metadata to determine which releases contain the affected component.

### Provenance

Provenance records where an artifact came from and how it was produced. Useful provenance may include source repository, commit, build workflow, builder identity, build time, dependency inputs, and signing information.

Provenance helps prove that an artifact came from the expected pipeline rather than an unknown machine.

### Compliance

Many organizations must prove that production changes followed approved processes. Artifact metadata can support evidence for review, testing, approval, segregation of duties, vulnerability scanning, and deployment history.

### Deployment Consistency

Consistent deployments depend on stable inputs. If each environment rebuilds the application, every deployment can produce a slightly different result. If each environment deploys the same artifact, failures are easier to compare and releases are easier to reason about.

## Artifact Lifecycle Diagram

```mermaid
flowchart TD
    Developer[Developer]
    SourceCode[Source Code]
    Build[Build]
    Artifact[Artifact]
    Repository[Artifact Repository]
    Deployment[Deployment]
    Production[Production]

    Developer --> SourceCode --> Build --> Artifact --> Repository --> Deployment --> Production
```

## Artifact Promotion Diagram

```mermaid
flowchart LR
    Artifact[Immutable Artifact]
    Dev[Development]
    Test[Testing]
    Staging[Staging]
    Prod[Production]

    Artifact --> Dev --> Test --> Staging --> Prod
```

## Platform Engineer Perspective

Artifacts are one of the most important concepts in Platform Engineering because they create a stable boundary between many moving parts.

### CI

CI creates and validates artifacts. A good CI pipeline does not merely run tests; it produces a trusted output with metadata, logs, checksums, and evidence.

### CD

CD promotes and deploys artifacts. The deployment pipeline should select an existing artifact, verify policy, and release it to an environment without rebuilding the application.

### GitOps

GitOps systems often store the desired state of an environment in Git. That desired state commonly references artifact versions, image tags, image digests, Helm chart versions, or release manifests.

GitOps works best when those references are immutable. If Git says production should run a specific image digest or chart version, the platform can reconcile toward a known target.

### Kubernetes

Kubernetes does not deploy source code. It runs containers described by manifests. Those manifests reference container images, configuration, secrets, volumes, and runtime policies.

For Kubernetes workloads, the container image is the primary application artifact. Helm charts and Kubernetes manifests may also be artifacts because they package deployment intent.

### Containers

Containers made artifact thinking more visible. A container image packages an application filesystem, runtime dependencies, metadata, and entrypoint into one deployable unit.

The next lesson, **Why Containers Changed Everything**, explains why this packaging model changed how teams build and run software.

### Cloud Deployments

Cloud platforms deploy built things: images, functions, archives, machine images, charts, infrastructure modules, or release bundles. Platform engineers design the path from artifact repositories to cloud runtime environments so deployments are repeatable, observable, and secure.

## Practical Example

Imagine an orders service. A developer merges a change that fixes tax calculation. CI checks out the commit, runs tests, builds a container image, attaches metadata, and publishes the image as `orders-api:2.3.7` with a content digest.

The deployment pipeline does not rebuild the service for each environment. It deploys that image to development, then testing, then staging, then production. Each environment supplies its own configuration, such as database endpoints, credentials, feature flags, and scaling settings, but the application artifact remains the same.

If production fails, the team can ask precise questions:

- Which artifact is running?
- Which commit produced it?
- Which CI build created it?
- Which dependencies are inside it?
- Which previous artifact should we roll back to?

Those questions are answerable because the artifact has identity.

## Production Reality

In production systems, artifacts are not just build outputs. They are operational records.

Large organizations may have thousands of artifacts across services, environments, regions, and teams. Without standards, teams invent inconsistent names, overwrite tags, lose old releases, skip metadata, and deploy outputs that cannot be traced. This creates real production risk.

A production-ready artifact strategy usually includes:

- Standard naming conventions.
- Immutable versions or digests.
- Repository access control.
- Automated scanning.
- SBOM generation.
- Provenance records.
- Retention policies.
- Promotion workflows.
- Deployment inventory.
- Rollback procedures.

The goal is not bureaucracy. The goal is to make the safe path easier than the unsafe path.

## Engineering Story

A team once deployed a web service by rebuilding from the `main` branch during each environment deployment. The testing deployment passed in the morning. Later that day, the production deployment rebuilt from the same branch and failed immediately.

At first, the team suspected the production database. Then they compared the build logs and discovered that the production rebuild downloaded a newer transitive dependency. The source code looked the same, but the artifact was different. Testing had validated one output. Production received another.

The fix was not only to pin the dependency. The team changed the delivery model: CI now builds one artifact, publishes it to an artifact repository, records its digest and metadata, and promotes that same artifact through every environment.

After that change, deployment investigations became simpler. If staging and production used the same artifact, the team investigated environment differences. If they used different artifacts, the release process was the first suspect.

## Interview Questions

Use these questions to test artifact understanding:

- What is an artifact, and how is it different from source code?
- Why should artifacts be immutable after publication?
- What problems do artifact repositories solve?
- Why should teams promote the same artifact instead of rebuilding for production?
- How would you version artifacts for a service deployed many times per day?
- What evidence would you attach to an artifact for supply chain security?
- How would you prove which artifact is running in production?
- How should a platform handle teams that currently use mutable `latest` tags?

More detailed practice questions are available in [Artifact interview questions](../../interview/04-artifact.md).

## Key Takeaways

- An artifact is the finished output of a build process.
- Artifacts are different from source code because they are built delivery units, not editable inputs.
- Artifact repositories store build outputs so systems can retrieve, scan, promote, deploy, and audit them.
- Immutable artifacts preserve trust between testing and production.
- Mature delivery systems build once and promote the same artifact across environments.
- Platform engineers use artifact identity to support traceability, rollbacks, compliance, supply chain security, and deployment consistency.

## Further Reading

- [System Map](../SYSTEM-MAP.md)
- [What Actually Happens During a Build?](03-what-happens-during-a-build.md)
- [Artifact interview questions](../../interview/04-artifact.md)

## Common Misconceptions

### "The artifact is just a file"

The file matters, but the identity and evidence around it matter too. A production-grade artifact should be connected to source, build logs, checksums, scans, signatures, SBOM, provenance, and deployment history.

### "We can always rebuild it later"

Maybe, but rebuilding later may not produce the same output. Dependencies, registries, tools, base images, caches, and build environments can change. Retaining the original artifact is safer for rollback and audit.

### "A Git tag is enough"

A Git tag identifies source, not necessarily the exact built output. The artifact still needs its own identity because builds can vary even when source appears fixed.

### "Latest is convenient"

Tags like `latest` are convenient for local testing, but dangerous as production identifiers if they are mutable. Production systems should prefer immutable versions, digests, or release references.

## Summary

An artifact is the finished output of a build process. It may be an executable, binary, JAR, WAR, wheel, ZIP package, static website bundle, container image, Helm chart, Terraform module, or another packaged delivery unit.

Artifacts exist so teams can store, identify, test, scan, promote, deploy, roll back, and audit software in a repeatable way.

The most important principle is immutability: once an artifact is created and published, it should not change. If something changes, create a new artifact with a new identity.

Modern delivery systems build once and promote the same artifact through development, testing, staging, and production. This creates confidence that production receives the same output that was validated earlier.

Next lesson: **Why Containers Changed Everything**.
