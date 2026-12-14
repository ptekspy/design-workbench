# Release criteria and evidence gates

[Plan](README.md) · [Tasks](Tasks.md) · [Contributor guide](Working-on-a-task.md) · [Architecture](Architecture.md) · [Decisions](Decisions.md)

## Local qualification (before hosting)

- [ ] Reference journey works from fresh CPU-only checkout without Docker, AI/ML or paid external infrastructure.
- [ ] All feature tasks completed with actual positive, failure and integration evidence; unresolved unsupported combinations excluded from support claims.
- [ ] Early threat model and architecture decisions reviewed, high/critical security findings fixed and independently rechecked; permissions and recovery exercised.
- [ ] Reproducible artifacts, pinned dependencies, license/SBOM inventory, versioned migration and rollback; backup restored and verified locally. No credentials or private records committed.
- [ ] Operational topology, monitoring, capacity, failure drills, upgrade, incident response, operator/user docs and support matrix rehearsed with local fixtures.
- [ ] Performance: 100,000 document nodes on declared CPU reference; initially target p95 pointer-to-visible change <=100ms for supported viewport operations and <2GB browser memory, calibrate using evidence. 50 simulated collaborators; converge and preserve source after conflicts. Actual observed numbers and limitations must be recorded.

## Product-specific gate

First-party local/team/admin features remain publicly available and self-hostable under Apache-2.0. No paid feature gates or compulsory telemetry. Apache-2.0 does not prohibit independent commercial forks; project governance establishes the commitment. Supported TSX/CSS subset only; unknown source is inert or read-only.

No arbitrary React lossless roundtrip claim; no code execution from untrusted import. No closed required first-party service or paid-only enterprise functionality.

The local candidate and regulated/live approval are separate evidence: synthetic development is possible without access to live systems. Actual external authorizations, approved specialist reviews and security/operational evidence must exist before any affected production scope can launch. No unchecked approval can be inferred from a software test.

## Final hosting and deployment only

Follow [E32 · Hosting and production deployment](E32-Hosting-and-production-deployment/E32.md) only after [E31 · Production-ready local release](E31-Production-ready-local-release/E31.md) is complete. Select approved infrastructure, configure production secrets and network policies, provision hosted staging, rehearse rollback and restore, perform smoke checks, then launch approved scope. No production resources are created by this planning repository.
