# State of the Art – Competition

Competitor analysis for the SBOM/AIBOM tool — features, UX, reusable code.

## Summary — reusable parts

Across the 10 tools, the reusable pieces cluster on two stages — **extraction** (pull dependencies/components out of a repo or package) and **matching** (map them to CVEs). The **relevance layer** (is a finding actually exploitable here?) is the consistent gap. Tools split cleanly into "reuse the code" vs "reuse the idea," mostly along licensing lines.

### Directly reusable (permissive: MIT / Apache-2.0)
- **OSV-Scanner** (Apache-2.0, Go) — OSV.dev API + OSV schema + OSV-Scalibr library. Strongest backbone candidate: covers matching *and* extraction, PURL-based.
- **Syft + Grype** (Apache-2.0, Go) — Syft catalogers (per-ecosystem extraction), Grype (matching engine), OpenVEX. Clean "build the SBOM once, scan many times" split.
- **Trivy** (Apache-2.0, Go) — `fanal` (image/fs analysis library), `trivy-db`, VEX, modular analyzers.
- **Dependency-Track** (Apache-2.0, Java) — multi-source vulnerability aggregation, policy engine, EPSS, CycloneDX ingestion; "persistent inventory + alert on new CVE" pattern.
- **GUAC** (Apache-2.0, Go) — collector/ingestion architecture, normalization layer, GraphQL graph model. AIBOM-relevant.
- **ModelScan** (Apache-2.0, Python) — byte-level static analysis of model artifacts; the AIBOM / model-integrity bridge.
- **Dependabot** (MIT, Ruby) — per-ecosystem parser pattern (`FileFetcher → FileParser → UpdateChecker → FileUpdater`), credential-proxy pattern, `smoke-tests` fixtures.
- **Socket CLI** (MIT, TS) — CLI reusable; ideas: behavioral risk signals, install-time firewall, LLM code inspection.

### Design / ideas only (license or proprietary limits code reuse)
- **Renovate** (AGPL-3.0) — strong design (managers/datasources + platform-abstraction), but copyleft. Borrow the design, especially platform independence.
- **Snyk** (proprietary core) — ideas only: reachability, IDE-native DX, fix-PR UX.

### The building blocks for our tool
- **Extraction** → Syft catalogers, OSV-Scalibr, Dependabot's parser pattern, Trivy `fanal`
- **Matching** → OSV.dev API + OSV schema (PURL-based)
- **Relevance layer** → VEX/OpenVEX (Trivy, Grype) + reachability (OSV-Scanner, Snyk-as-idea) — the thin, underserved part, and the AI-first opening
- **Aggregation / provenance** → GUAC's graph model
- **AIBOM** → ModelScan (model integrity) + GUAC (provenance)

## Tools

### Dependabot

Baseline — open source ([dependabot-core](https://github.com/dependabot/dependabot-core), MIT, Ruby), and its weak spots are basically the problems we'd want to solve.

**Features**
- Opens PRs to bump deps — routine version updates + security fixes (security ones come from the GitHub Advisory Database, only when a fix exists)
- Surfaces alerts by matching your dependency graph against GHSA
- Configured with one `.github/dependabot.yml` (schedules, grouping, ignore rules, target branch)
- ~28 ecosystems (npm, pip, go, cargo, maven, docker, github-actions…)
- Auto-rebase, auto-merge, private registry support

**How it feels**
- Great on small repos: zero-setup, updates just appear
- Noisy on bigger projects: 50+ PRs/week, and real issues can get buried
- Flags that a package is vulnerable, not whether you actually *use* the vulnerable code — so a lot of the noise is un-actionable transitive stuff
- Trust issues: a recent Go crypto fix opened thousands of PRs on unaffected repos, and a maintainer [called it a "noise machine"](https://www.theregister.com/2026/02/24/github_dependabot_noise_machine/)
- Tied to GitHub

**Reusable**
- MIT, so we can actually borrow the code, not just look
- Clean plugin architecture: every ecosystem = the same four steps (`FileFetcher → FileParser → UpdateChecker → FileUpdater`, plus `MetadataFinder`)
- The fetch/parse half is exactly our "pull deps out of a repo" step — design carries over even if we don't use Ruby
- Per-ecosystem folders double as a free spec for where deps live per ecosystem
- Also worth a look: the credential-proxy (core never sees registry secrets) and `smoke-tests` (ready-made manifest fixtures)

### Renovate

Dependabot's main rival — open source ([renovatebot/renovate](https://github.com/renovatebot/renovate), AGPL-3.0, TypeScript). It addresses two of Dependabot's main weaknesses: PR volume and GitHub lock-in.

**Features**
- Same core idea as Dependabot (opens PRs to update dependencies), but supports GitHub, GitLab, Bitbucket, Azure DevOps, Gitea, Forgejo, and Gerrit — not GitHub-only
- Groups related updates into a single PR by default (community presets), which reduces PR volume
- Dependency Dashboard: a single issue to view, approve, and control pending updates
- Shareable config presets (with inheritance) and monorepo support
- Merge Confidence data (adoption rate, CI pass rate, package age) to help assess an update
- 90+ package managers; runs as a hosted app, self-hosted, or in CI; supports automerge and scheduling

**How it feels**
- Suits teams that want fine-grained control; the trade-off is a steeper configuration burden
- Configuration-heavy — often described as "[more YAML than code](https://safeguard.sh/resources/blog/dependabot-vs-renovate-operational-experience)", with preset inheritance that can be hard to follow
- Expect a noisy initial period after adoption, before it stabilizes
- Common summary: Dependabot leans set-and-forget, Renovate trades simplicity for configurability

**Reusable**
- Same plugin model as Dependabot, in TypeScript: managers (ecosystem parsers) + datasources (registry connectors) + a platform-abstraction layer
- The platform-abstraction layer is the most useful part — it's the cross-platform independence Dependabot lacks
- Caveat: AGPL-3.0 is strong copyleft — reusing the design is fine, but reusing code has licensing implications

### Snyk

The commercial benchmark for developer-focused SCA — [snyk/cli](https://github.com/snyk/cli); the platform, vulnerability database, and reachability engine are proprietary. TypeScript/C/Go.

**Features**
- Four scanners in one CLI: Open Source (SCA), Code (SAST), Container, and IaC
- Automated fix PRs when a patched version exists
- Reachability analysis — checks whether a vulnerable dependency is actually called, to reduce false positives
- IDE plugins and PR annotations, so findings surface inside the developer's workflow
- `snyk monitor` for continuous monitoring; license compliance; SBOM output

**How it feels**
- Widely regarded as the most polished developer experience in the category — IDE-native, fast, with contextual fixes
- Reachability analysis meaningfully cuts false-positive noise
- Main friction is commercial: the free tier caps tests (around 200 open-source tests/month), which a busy team can exhaust quickly, and paid plans start near [$25/developer/month](https://dev.to/rahulxsingh/snyk-pricing-in-2026-free-plan-team-business-and-enterprise-costs-breakdown-5e88)
- Snyk Code (SAST) is seen as less mature than the SCA side — more false positives, less context
- Vendor and proprietary-database lock-in

**Reusable**
- Limited for code reuse — the CLI is closed to contributions and the core (database, reachability engine) is proprietary
- The value is in the ideas, not the code: reachability as a noise filter, IDE-native delivery, and the fix-PR UX are the bars to match
- Best treated as a benchmark for "good developer experience," not as a parts donor

### OSV-Scanner

Apache-2.0, Go — and built as a thin frontend over components designed to be reused, which makes it the most directly reusable tool here. [google/osv-scanner](https://github.com/google/osv-scanner).

**Features**
- Scans lockfiles and SBOMs across 11+ ecosystems / 19+ lockfile types
- Layer-aware container image scanning
- Matches against OSV.dev (which aggregates GitHub Advisories, RustSec, PyPA, and more), with precise version-range matching that keeps false positives low
- Guided remediation (experimental) suggests upgrade paths for npm and Maven
- Call analysis / reachability (experimental) — checks whether a vulnerable function is actually used
- Offline scanning against a local copy of the database

**How it feels**
- Lightweight: a single Go binary, quick to install, clean tabular output
- Trusted for accuracy — minimizing false positives is a stated project goal, and the precise matching delivers on it
- Limitation: it doesn't resolve transitive dependencies out of the box (it scans what's already in the lockfile)
- Reachability and guided remediation are still experimental and cover only a couple of ecosystems

**Reusable**
- Apache-2.0 license — permissive, so this is something we can build on directly, not just reference
- OSV.dev API: a free, machine-readable vulnerability database that matches on PURL + exact version ranges — precisely the "match dependencies to CVEs" join key we'd need
- OSV schema: the data model for "package X, versions A–B → vulnerability Y" — adoptable as-is instead of inventing our own format
- OSV-Scalibr: the extensible package-detection library underneath it, embeddable in Go — covers the extraction half
- deps.dev API for dependency resolution, license, and deprecation data

### Trivy

Apache-2.0, Go — a scanner from Aqua Security that covers a lot in a single binary. [aquasecurity/trivy](https://github.com/aquasecurity/trivy).

**Features**
- Vulnerability scanning for OS packages and language dependencies
- Generates and scans SBOMs (CycloneDX, SPDX)
- Also covers IaC/misconfigurations, secrets, and licenses — in a single pass
- Targets: container images, filesystems, git repos, VM images, and Kubernetes clusters
- VEX support, to suppress findings that aren't exploitable in context
- Local cached database, so scans are fast after the first download

**How it feels**
- Low friction: near-zero config, fast, and free with no paid tier
- Strong CI/CD integration (GitHub Actions, GitLab CI, and others)
- Known for [false positives](https://www.peerspot.com/products/trivy-pros-and-cons), especially on OS-package matching
- No dashboard or UI — output is CLI/JSON only, and there's no fix automation
- "precise" vs "comprehensive" modes let you trade coverage against noise

**Reusable**
- Apache-2.0 — permissive, and usable as libraries, not only as a CLI
- Modular scanners and analyzers you can pick from
- fanal: the container-image/filesystem analysis library underneath (covers the extraction side)
- trivy-db: the vulnerability database backend
- VEX handling is a concrete precedent for a relevance/suppression layer

### Grype + Syft (Anchore)

A pair, not one tool — Syft generates the SBOM, Grype scans it for vulnerabilities. Both Apache-2.0, Go, and usable as libraries. [anchore/grype](https://github.com/anchore/grype) · [anchore/syft](https://github.com/anchore/syft).

**Features**
- Syft: generates SBOMs (SPDX, CycloneDX) from container images and filesystems, via per-ecosystem catalogers
- Grype: scans images, filesystems, or a pre-generated SBOM for known vulnerabilities across OS and language ecosystems
- Risk prioritization using EPSS and KEV
- OpenVEX support, to filter out findings that aren't exploitable in context
- Single binaries with no external dependencies; multiple output formats (table, JSON, CycloneDX)

**How it feels**
- Clean split: build the SBOM once with Syft, then scan it repeatedly with Grype — fast and CI-friendly
- SBOM-first scanning tends to reduce false positives, since Grype only looks at what's actually inventoried
- Historically criticized for false positives from "cross-ecosystem confusion" (a vuln from one ecosystem applied to a similarly named package in another), though [substantially reduced over the past year](https://securityboulevard.com/2025/06/time-to-take-another-look-at-grype-a-year-of-major-improvements/)
- Trusted as a first-line scanner (for example, used at Chainguard)

**Reusable**
- Apache-2.0 — permissive; both ship as Go libraries you can embed, not just CLIs
- Syft catalogers: per-ecosystem extraction — directly relevant to the "pull components out of a repo/image" step
- Grype: a reusable matching engine
- OpenVEX integration as a suppression/relevance precedent
- The generate-SBOM-once / scan-many split is a clean architecture pattern worth borrowing

### Socket.dev

A different approach — instead of matching known CVEs, it analyzes package *behavior* to catch supply-chain attacks. MIT, TypeScript. [SocketDev/socket-cli](https://github.com/SocketDev/socket-cli).

**Features**
- Detects malware, install scripts with network access, obfuscated code, typosquatting, dependency confusion, protestware, and compromised maintainers
- Combines static analysis with [LLM-based code inspection](https://appsecsanta.com/socket) of new package versions, often within seconds of publication
- GitHub App that scans pull requests; CLI that wraps npm/yarn/pnpm/pip
- "Socket Firewall" — a proxy that blocks malicious packages at install time
- Integrations across IDEs, CI/CD, SCM, and SIEM tools

**How it feels**
- Proactive: catches threats before a CVE exists, so it complements rather than replaces CVE scanners
- Install-time blocking feels like a safety net, not just a report
- A different paradigm (behavioral risk, not known-vulnerability coverage), so it's additive — you'd still run a CVE scanner alongside it

**Reusable**
- MIT — permissive; the CLI is reusable, though the deep analysis runs on their platform
- Reusable ideas: behavioral risk signals and an install-time firewall/proxy
- LLM-based inspection of package source is a reusable technique, not just a data feed

### OWASP Dependency-Track

A platform, not a CLI — you feed it SBOMs and it continuously monitors your components. Apache-2.0, Java. [DependencyTrack/dependency-track](https://github.com/DependencyTrack/dependency-track).

**Features**
- Ingests CycloneDX SBOMs via REST API, CI plugins, or web UI
- Maintains a persistent inventory of components across your whole project portfolio
- Continuous monitoring — alerts when a new vulnerability affects already-deployed software
- Pulls vulnerability intelligence from NVD, OSV, GitHub, and VulnDB
- Policy engine, EPSS scoring, and a portfolio dashboard

**How it feels**
- Strong for organization-wide visibility and continuous (not point-in-time) monitoring
- Setup is heavier — a server with a Postgres database, Docker Compose deployment, and a non-trivial v4→v5 migration
- It doesn't generate SBOMs itself; you bring your own

**Reusable**
- Apache-2.0 — permissive
- Reusable patterns: multi-source vulnerability aggregation, a policy engine, EPSS integration, and CycloneDX ingestion
- The "persistent inventory + alert on new CVE" model is a strong pattern, distinct from one-shot scans

### GUAC

Not a scanner — an aggregation layer that pulls SBOMs, provenance, and vulnerability data into a queryable graph. Apache-2.0, Go, OpenSSF incubating. [guacsec/guac](https://github.com/guacsec/guac).

**Features**
- Ingests SBOMs (SPDX, CycloneDX), SLSA provenance, vulnerability data (OSV, CSAF/VEX), in-toto/ITE6 attestations, Scorecard, and OpenVEX
- Normalizes it all into a queryable graph, exposed via a GraphQL API
- Pluggable collectors for ingestion, with multiple storage backends (Postgres, in-memory; experimental Redis/TiKV)
- Answers cross-cutting questions like "which projects depend on this vulnerable library?" or "what's the provenance of this component?"

**How it feels**
- Powerful for supply-chain questions no single scanner can answer
- Infrastructure-heavy and earlier-stage — it's plumbing you assemble, not a turnkey scan

**Reusable**
- Apache-2.0 — permissive, Go, usable as libraries
- Reusable pieces: the collector/ingestion architecture, the normalization layer, and the graph + GraphQL data model
- Directly relevant to AIBOM: a graph linking components, provenance, and vulnerabilities is close to what an AI BOM needs to represent

### ModelScan

The AI-native piece — it scans the model *file* for malicious code, which dependency/CVE scanners don't touch. Apache-2.0, Python. [protectai/modelscan](https://github.com/protectai/modelscan).

**Features**
- Statically scans ML model files for malicious code / unsafe deserialization, without loading them
- Supports pickle-based formats (PyTorch, sklearn, XGBoost, joblib), TensorFlow SavedModel (protobuf), and Keras (H5/V3)
- Ranks findings by severity (Critical → Low)
- CLI plus a Python API; integrates into CI

**How it feels**
- Simple and fast, and it fills a real gap — loading a model (e.g. `torch.load`) can execute embedded code
- Narrow by design: it scans model artifacts only, and detection is signature-based

**Reusable**
- Apache-2.0 — permissive, Python, embeddable
- The reusable idea is byte-level static analysis of serialized model artifacts — a technique dependency scanners don't have
- The most direct bridge to the AIBOM side of the project: verifying model integrity, not just package versions

---
Source & discussion: [issue #1](https://github.com/RedHatResearch/sbom-security/issues/1#issue-4718035204)