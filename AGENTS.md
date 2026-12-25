# Repository Instructions (`experto-hub/system-proof`)

## 1. Domain Boundary (Standalone Public Framework)

`experto-hub/system-proof` is a standalone, public Java 21 framework for typed system-test topologies, protocol-level causal observation/control, and secret-safe failure diagnostics.

- **Outside Experto Hub Control Plane:** `system-proof` is an independent library under the `Private Projects` portfolio domain — not an Experto Hub runtime capability (`expertoctl` / `experto-infrastructure`). Never couple modules, tests, or CI workflows to private Experto Hub hosts, self-hosted runners, or internal network endpoints.
- **Public Repository Safety:** Never commit credentials, private endpoints, internal hostnames/IPs, or unsanitized troubleshooting dumps (`ADR 0010`, `ADR-03`, `ADR-08`).

## 2. Capabilities-First Governance (`EXP-REF-009`)

- **XWiki Single Source of Truth (`xwiki-mcp`):** `PrivateProjects/SystemProof` (`PrivateProjects/SystemProof/WebHome`, `AmlT1CausalProofAndVerdicts`, `CandidateProofDslAndCompiler`, `BuildMeasurementAndReactorParallelism`; never write under admin-locked `Experto.*`).
- **OpenProject Work & Kanban Tracking (`openproject-mcp`):** `Private Projects -> System Proof` (`identifier: system-proof`, project `id: 21`, Kanban board `#34`). Do not self-start `On hold` portfolio gates (such as candidate `@Proof` DSL work in `OP#144`) without explicit Owner commissioning; always pass `lockVersion` on updates.

## 3. Architecture, Branch & Verification Rules

- Write all Java code, tests, documentation, commits, and pull requests in English.
- **Module isolation:** Keep `system-proof-core` independent of JUnit 5 and Testcontainers, and `system-proof-junit5` independent of Testcontainers (`CoreModuleBoundaryTest`, `Junit5ModuleBoundaryTest`).
- **Branch model:** `develop` is the default integration branch; feature and fix pull requests target `develop`, and release pull requests promote reviewed `develop` commits to `main`. Never force-push protected branches.
- **Verification before handoff:**
  - Run `./mvnw clean test` (unit and architecture boundaries) and `./mvnw clean verify` (Docker/Failsafe integration tests when runtime or adapter code changes).
  - Always run `git diff --check` before committing.
