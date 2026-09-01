How the tool avoids resolving the same dependencies over and over, and how work is spread across processes.

Source: [sbom-security](https://github.com/RedHatResearch/sbom-security) · Milestone 1: [Milestone 1 — MVP](Milestone-1-—-MVP)

## The idea

Milestone 1 resolved a project's dependencies on every request. Nothing was kept, so the same work was repeated endlessly across requests that overlapped heavily.

The change rests on one property: **a published package version is immutable.** `express@4.18.0` will always declare exactly the dependencies it declares today. That makes the answer worth storing permanently.

package  ->  cache?  ->  yes: read the file
->  no:  ask deps.dev, store, continue



## What is stored

Each package version gets **one file holding only its direct dependencies**. Not a flattened tree.

That distinction matters. A tree flattened to depth 3 is only valid for depth 3 — it cannot answer a deeper question, and it stores the same subtrees repeatedly. Keeping only direct dependencies makes each entry complete and permanently valid, and turns depth into a property of the walk rather than of the stored data. Every entry is then reusable by any query at any depth.

Files rather than a database: the data is a plain key-to-document mapping, and files mean one less service to run. The filename is the URL-encoded Package URL, kept flat — encoding it rather than mirroring it as directories means a package name can never be read as a path, so no crafted name can write outside the cache.

Writes go to a temporary file and are then renamed, because a rename is atomic. A reader sees either the old contents or the new ones, never half a file, even with several workers running.

## What is not cached

**Vulnerability data.** Which advisories affect a version changes whenever a new one is published, so that lookup stays live on every request. Two kinds of data, two lifetimes:

| | Changes? | Cached |
| --- | --- | --- |
| A version's dependencies | Never | Permanently, no invalidation |
| Vulnerabilities affecting it | Constantly | Not at all |

This is visible in the timings below: the warm request is not instant, and the time remaining is exactly the live vulnerability lookup.

## Walking the tree

`resolve_tree` expands breadth-first, fetching each level concurrently. Packages already seen are never expanded twice, which also means a dependency cycle terminates rather than running forever.

A walk stopped by the depth limit reports `truncated`, and packages the registry could not resolve are listed rather than passed over silently. A partial answer must never read as a clean one.

## Workers

Requests can be handed to a worker instead of waiting:

| Endpoint | Purpose |
| --- | --- |
| `POST /jobs/npm-package` | Submit; returns an identifier immediately |
| `GET /jobs/{id}` | Status, and the report once finished |

The job identifier is the Package URL plus the depth, and arq refuses a job whose identifier is already present. Two callers asking the same question therefore share one piece of work. Depth is part of the identifier because a shallower walk answers a different question about the same package.

Completion can be collected by polling, or delivered to a `callback_url`. A callback that cannot be reached is passed over: work that already succeeded must not be discarded because the caller went away, and the result stays available to collect.

Workers hold nothing between jobs, so any number can run against the same queue. The API and the workers share one cache volume, so whatever a worker resolves is immediately available to a request.

## Results

**Concurrent advisory fetches** — OWASP NodeGoat, 1091 packages, 130 vulnerable:

| | Time |
| --- | --- |
| Sequential | 33.2s |
| Concurrent | 4.94s |

Identical output. Time scaled with the number of distinct advisories rather than the number of packages, which is what identified the sequential fetches as the entire cost.

**Caching** — `express@4.18.0` at depth 3, 56 packages, 7 findings:

| | Time |
| --- | --- |
| Cold | 2.81s |
| Warm | 0.83s |

## Decisions

**deps.dev supplies resolved versions.** A package declares ranges; an SBOM needs exact versions. Resolving ranges means reimplementing part of npm's resolver, and every subtle error there produces a wrong vulnerability match. deps.dev publishes resolved graphs already.

**arq rather than Celery.** The codebase is asyncio throughout; Celery's workers are synchronous. The work here is uniform and parallel rather than orchestrated, so Celery's orchestration features would be weight without benefit. The work lives in `jobs.py` and imports nothing from the queue — only `queue.py` and `worker.py` know what runs it, which is also why the work can be tested with no Redis present.

**Non-root containers own their cache directory.** Docker seeds a named volume from the image, ownership included, so the directory is created and given to the unprivileged user at build time. Without that the volume arrives owned by root and the process cannot write to it — a cost of running as non-root, and one worth paying deliberately.

## Limitations

- A network failure or rate limit from OSV surfaces as a 500 rather than a handled error
- Severity is reported as a label, without CVSS or EPSS
- npm only
- The queue covers the package endpoint; lockfile and repository reports remain synchronous
- Tamper-evident audit logging is designed but not built

## Next

Milestone 1 answers whether a CVE exists. Nothing yet answers whether it matters. That gap — reachability, VEX, and AI-assisted assessment — was the one common to every tool in the [competitor analysis](State-of-the-Art-–-Competition), and is the direction with the clearest opportunity.

The cheapest opening move is already in data being parsed and discarded: lockfiles mark development dependencies with `"dev": true`, and build tools never reach production.

---
Source & discussion: [Milestone 2 issue](https://github.com/RedHatResearch/sbom-security/issues/11#issue-5316618326)