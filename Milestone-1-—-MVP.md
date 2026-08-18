What was built for Milestone 1, how it works, and the decisions behind it.

Source: [sbom-security](https://github.com/RedHatResearch/sbom-security) · Requirements: [#6](https://github.com/RedHatResearch/sbom-security/issues/6) · Description: [#5](https://github.com/RedHatResearch/sbom-security/issues/5)

## What it does

Given an npm package or a repository, the service returns every dependency with its exact version and the known vulnerabilities affecting those versions, as JSON over a REST API.

```
input  ->  resolve dependencies  ->  normalize to PURL  ->  match against OSV.dev  ->  report
```

## Endpoints

| Endpoint | Purpose |
| -------- | ------- |
| `POST /reports/npm-lockfile` | Report on a repository, submitted as its `package-lock.json` |
| `GET /reports/npm-package?name=&version=` | Report on a single package at an exact version |
| `GET /health` | Liveness check |

Interactive documentation is generated from the type hints at `/docs`.

## Modules

| Module | Responsibility |
| ------ | -------------- |
| `lockfile.py` | Read `package-lock.json` into name/version pairs |
| `purl.py` | Normalize those to Package URLs |
| `osv.py` | Query OSV.dev and reduce its records to the fields used |
| `report.py` | Assemble dependencies and findings into a report |
| `api.py` | REST interface |
| `models.py` | Typed data structures shared across the above |

## Decisions and why

**Match on Package URL, not CPE.** CPE identifiers are generic product strings and are the documented source of false positives in OWASP Dependency-Check, where a name matches across ecosystems it does not belong to. Package URLs (`pkg:npm/express@4.18.0`) are ecosystem-native, so matching is exact by construction.

**Consume OSV.dev rather than build a vulnerability database.** OSV aggregates GitHub Security Advisories, PyPA, RustSec, the Go vulnerability database and around twenty further feeds behind one schema with consistent version-range semantics. Maintaining a database is the most expensive part of a scanner; Grype, Trivy and Dependabot each carry that cost. This project does not.

**A repository is submitted as its lockfile, not as a URL to clone.** The lockfile is the authority on what is actually installed, and this avoids giving the service network access to arbitrary repositories.

**A bare package is reported on alone.** Resolving a package's dependencies from the registry means turning declared version ranges into exact versions — reimplementing part of npm's resolver. A lockfile has already done that work, so the honest MVP reports on the package itself and directs whole-tree questions to the lockfile endpoint.

**Vulnerability aliases are surfaced.** OSV identifiers are usually `GHSA-…`; the CVE number appears in the record's aliases. Both are reported, so a finding shows the CVE a developer expects to see.

**A short batch response is treated as an error.** OSV's batch endpoint returns results positionally. A short response would silently attribute one package's vulnerabilities to another, which is a correctness failure in a security tool, so the client refuses to continue rather than guessing.

## What was reused

Recorded in [ATTRIBUTIONS.md](https://github.com/RedHatResearch/sbom-security/blob/main/ATTRIBUTIONS.md).

- **OSV.dev** — the vulnerability database and its schema. The largest single piece of reuse.
- **packageurl-python** (MIT) — the Package URL specification, rather than reimplementing it.
- **Designs, not code** — the components identified as reusable in the [competitor analysis](State-of-the-Art-–-Competition) are written in Go or Ruby and cannot be imported into a Python project. Syft and Grype's separation of "produce the inventory" from "analyze the inventory" is reflected in the module split; Dependabot's one-parser-per-ecosystem pattern in how `lockfile.py` is isolated; Dependency-Check serves as the counter-example that justifies matching on Package URLs.

This is worth noting for later planning: in Python, reuse happens at the data and design layers, not the code layer.

## Verification

- 34 tests, none of which touch the network — the OSV client accepts an injectable transport, and the API injects its client
- Pylint 10.00/10
- Tests and lint run in CI on every push and pull request
- Containerized, running as an unprivileged user

## Out of scope for Milestone 1

Ecosystems beyond npm; registry authentication; resolving a bare package's dependency tree; reachability and exploitability analysis (VEX); AI-assisted relevance; version management; performance work.

## Known limitations

- A network failure or rate limit from OSV surfaces as a 500 rather than a handled error
- Severity is reported as a label, without CVSS or EPSS scoring
- The npm-specific parts are small enough to refactor but are not yet behind a shared interface for further ecosystems