# Artifact interview questions

These questions assess whether a candidate understands artifacts as the immutable outputs of builds and can connect them to CI/CD, repositories, promotion, rollbacks, and platform engineering. They progress from junior-level fundamentals to staff-level system design judgment.

## 1. Junior: What is an artifact?

### Expected answer

An artifact is the finished output of a build process. It is the built object that can be stored, versioned, tested, scanned, promoted, deployed, or rolled back to.

### Deep dive

A strong answer distinguishes source code from built output. Source code is the editable input stored in Git. The artifact is the output created by the build and stored in an artifact repository or registry.

### Follow-up questions

- How is an artifact different from source code?
- What creates an artifact?
- Where should artifacts be stored?

### Common mistakes

- Saying artifacts are only container images.
- Confusing a Git repository with an artifact repository.
- Treating artifacts as temporary CI files with no long-term identity.

## 2. Junior: Give examples of software artifacts.

### Expected answer

Examples include executables, binaries, JAR files, WAR files, Python wheels, ZIP packages, static website bundles, container images, Helm charts, and Terraform modules.

### Deep dive

A candidate should understand that an artifact does not have to be a directly executable program. Deployment packages, infrastructure modules, and charts can also be artifacts when they are versioned build outputs consumed by delivery systems.

### Follow-up questions

- Which artifact type is common in Java applications?
- Which artifact type is common for containerized Kubernetes workloads?
- Can a Terraform module be an artifact? Why?

### Common mistakes

- Listing only language packages and ignoring deployment artifacts.
- Assuming artifacts must always contain compiled machine code.

## 3. Junior: Why do artifacts exist?

### Expected answer

Artifacts exist so teams have a stable delivery unit. Instead of each environment building its own output from source, teams create one artifact, store it, identify it, test it, and deploy it consistently.

### Deep dive

Artifacts reduce ambiguity. They let teams answer what was built, what was tested, where it is stored, which version is deployed, and what can be rolled back to.

### Follow-up questions

- What problems appear when teams deploy directly from a developer laptop?
- Why is a stable delivery unit useful for CI/CD?

### Common mistakes

- Treating artifacts as merely a convenience for file transfer.
- Ignoring traceability and repeatability.

## 4. Junior to mid-level: What is an artifact repository?

### Expected answer

An artifact repository stores build outputs, not source code. It provides a controlled place for publishing, downloading, scanning, retaining, and auditing artifacts.

### Deep dive

Examples include JFrog Artifactory, Sonatype Nexus, GitHub Packages, Google Artifact Registry, Amazon ECR, and Docker Hub. Some repositories store many package types, while others specialize in container images or ecosystem-specific packages.

### Follow-up questions

- How is an artifact repository different from Git?
- What metadata should an artifact repository keep?
- Why should deployment systems pull from trusted repositories?

### Common mistakes

- Saying Git is enough for all build outputs.
- Forgetting access control, retention, scanning, and audit needs.

## 5. Mid-level: Why should artifacts be immutable?

### Expected answer

Artifacts should be immutable so the thing tested is the same thing deployed. If an artifact changes after publication, teams lose confidence in test results, approvals, checksums, rollbacks, and audit records.

### Deep dive

Immutability means a published artifact version, tag, checksum, or digest should always identify the same content. If content changes, the team should publish a new artifact with a new identity.

### Follow-up questions

- What can go wrong with mutable tags like `latest`?
- How do checksums or digests support immutability?
- Should teams overwrite a production artifact to apply a hotfix?

### Common mistakes

- Assuming immutability is only a storage setting.
- Believing it is safe to replace an artifact if the version name stays the same.

## 6. Mid-level: How can artifacts be versioned?

### Expected answer

Artifacts can be versioned with semantic versions, build numbers, Git SHAs, immutable tags, release candidate labels, checksums, or digests. Mature systems often combine several of these.

### Deep dive

Semantic versions communicate release meaning to humans. Build numbers connect artifacts to CI runs. Git SHAs connect artifacts to source commits. Digests and checksums identify exact content. Release candidates identify artifacts being evaluated for release.

### Follow-up questions

- Is a Git SHA enough to identify an artifact completely?
- What does `1.4.0-rc.2` communicate?
- Why might a digest be safer than a mutable tag?

### Common mistakes

- Assuming a branch name is a safe production version.
- Using only `latest` in production.
- Forgetting that dependencies and build environments also affect output.

## 7. Mid-level: Why do teams promote artifacts instead of rebuilding for each environment?

### Expected answer

Teams promote the same artifact because rebuilding for each environment can produce different outputs. Promotion ensures that the artifact tested in one stage is the same artifact deployed later.

### Deep dive

Even with the same source commit, a rebuild can differ because dependencies, base images, build tools, environment variables, caches, timestamps, architecture, or registry contents changed. Promotion accumulates confidence around one known object.

### Follow-up questions

- What risks does a production-only rebuild introduce?
- How does promotion help incident response?
- How can environment-specific configuration be handled without rebuilding?

### Common mistakes

- Equating same source commit with same artifact.
- Baking environment-specific secrets into artifacts.
- Rebuilding in production because it feels cleaner.

## 8. Senior: How do artifacts enable repeatable deployments?

### Expected answer

Artifacts enable repeatable deployments by giving deployment systems a stable, versioned input. The deployment process can pull the same artifact into different environments and compare behavior without changing the application package itself.

### Deep dive

Repeatability improves when artifacts are immutable, stored in reliable repositories, referenced by exact versions or digests, separated from environment configuration, and connected to deployment metadata.

### Follow-up questions

- What should be environment-specific if the artifact stays the same?
- How would you prove what artifact is running in production?
- What deployment metadata would you record?

### Common mistakes

- Embedding all environment differences directly into separate artifacts.
- Ignoring the relationship between artifact identity and rollout history.

## 9. Senior: What role do artifacts play in CI/CD?

### Expected answer

CI builds and validates artifacts. CD promotes and deploys artifacts. The artifact is the handoff point between code validation and release automation.

### Deep dive

A strong CI/CD design builds once, attaches metadata and evidence, scans the artifact, stores it in a repository, and promotes the same artifact through environments with policy gates and deployment records.

### Follow-up questions

- What evidence should CI attach to an artifact?
- Where should security scanning happen?
- How should CD select the artifact to deploy?

### Common mistakes

- Treating CI and CD as independent scripts with no shared artifact identity.
- Running tests against one output and deploying another.

## 10. Senior scenario: A team rebuilds from the same Git commit before production. The staging deployment passed, but production fails. How would you investigate?

### Expected answer

First compare whether staging and production used the same artifact. If not, compare build logs, dependency versions, base images, build tool versions, environment variables, timestamps, architecture, caches, and artifact checksums or digests.

### Deep dive

The investigation should separate artifact differences from environment differences. If the artifacts differ, the release process is suspect. If the artifact is the same, focus on runtime configuration, infrastructure, data, traffic, secrets, dependencies, and permissions.

### Follow-up questions

- What evidence would prove the artifacts are identical?
- How would you prevent this failure pattern in the future?
- What policy would you add to the pipeline?

### Common mistakes

- Assuming the issue must be production infrastructure.
- Ignoring the possibility that the production rebuild produced a different output.

## 11. Senior scenario: A vulnerability is announced in a common library. How do artifacts help the organization respond?

### Expected answer

Artifacts help by connecting deployed releases to their dependencies through metadata and SBOMs. Teams can search artifact records to find which versions include the vulnerable component, prioritize exposed services, rebuild fixed versions, and verify deployment of patched artifacts.

### Deep dive

A mature response uses SBOMs, provenance, repository metadata, deployment inventory, runtime ownership, and vulnerability scanning results. The goal is to identify affected artifacts and environments quickly.

### Follow-up questions

- What if the organization has no SBOMs?
- How would you find which production services are affected?
- How do you prove the patched artifact is deployed?

### Common mistakes

- Searching only source repositories and ignoring what is actually deployed.
- Forgetting old artifacts that may still run in lower environments or disaster recovery.

## 12. Senior to staff: How would you design an artifact strategy for a growing engineering organization?

### Expected answer

Design a standard artifact lifecycle: build once in CI, publish to approved repositories, require immutable versions or digests, attach metadata, generate SBOM and provenance, scan artifacts, define promotion rules, enforce retention, and integrate deployment systems with artifact identity.

### Deep dive

A strong answer balances governance and developer experience. The platform should provide templates, paved-road pipelines, secure defaults, clear naming conventions, repository access controls, automated cleanup, rollback support, and visibility into which artifact is running where.

### Follow-up questions

- What policies should be enforced centrally?
- What flexibility should teams keep?
- How would you migrate teams already using inconsistent artifact practices?

### Common mistakes

- Designing a heavy approval process that teams bypass.
- Standardizing only container images while ignoring charts, packages, and infrastructure modules.
- Failing to provide tooling that makes the secure path the easiest path.

## 13. Staff scenario: Production runs hundreds of services across Kubernetes and cloud platforms. Leadership asks, "What exactly are we running?" How should a platform engineer approach this?

### Expected answer

Build an artifact inventory that connects runtime workloads to immutable artifact identities, source commits, build pipelines, SBOMs, owners, deployment events, environments, and risk signals. The platform should make this data queryable and continuously updated.

### Deep dive

The answer should connect Kubernetes image digests, Helm chart versions, GitOps desired state, cloud deployment records, artifact repository metadata, CI provenance, vulnerability scan results, and service ownership. The goal is operational truth, not just documentation.

### Follow-up questions

- Which systems would you integrate first?
- How would you handle workloads using mutable tags?
- What questions should the inventory answer during an incident?

### Common mistakes

- Relying on spreadsheets that drift immediately.
- Tracking source repositories but not deployed artifact digests.
- Ignoring ownership and environment context.

## 14. Staff scenario: A team wants to rebuild artifacts separately for each region because each region has different configuration. What guidance would you give?

### Expected answer

Keep the application artifact the same and externalize region-specific configuration through deployment configuration, environment variables, secrets, config maps, parameter stores, or runtime service discovery. Rebuild only when the application content changes.

### Deep dive

The candidate should recognize that environment differences are real but should not automatically create different application artifacts. The platform should support configuration injection, policy validation, and safe regional promotion without breaking artifact immutability.

### Follow-up questions

- When might separate artifacts actually be justified?
- How would you prevent secrets from being baked into artifacts?
- How does this affect rollback across regions?

### Common mistakes

- Treating every configuration difference as a reason to rebuild.
- Ignoring secret management and auditability.
- Assuming one artifact means one identical runtime environment.
