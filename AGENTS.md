# Contributor and coding-agent instructions

Read [Plan/README.md](Plan/README.md), [architecture](Plan/Architecture.md), [task index](Plan/Tasks.md), [working guide](Plan/Working-on-a-task.md), [decisions](Plan/Decisions.md) and [release criteria](Plan/Release-criteria.md).

- Claim one start-ready task and verify its hard prerequisites. Agree versioned fixtures and a shared interface owner. Integration prerequisites must be real before marking completion.
- Detailed engineering slices own feature implementation; broad original envelopes own integration and remaining scope. Do not implement overlapping modules twice.
- Implement actual behavior and independent tests; record commands, revision, observed output, limitations and downstream changes. Never invent completion, test evidence, support claims or regulatory approval.
- TypeScript/pnpm; DOM/browser as CSS layout oracle, SVG/Canvas2D for vector overlays, no required WebGL or GPU; local-first, PostgreSQL for multi-user persistence. No AI/ML.
- First-party local/team/admin features remain publicly available and self-hostable under Apache-2.0. No paid feature gates or compulsory telemetry. Apache-2.0 does not prohibit independent commercial forks; project governance establishes the commitment. Supported TSX/CSS subset only; unknown source is inert or read-only.
- No actual hosting, staging, production deployment, live financial/clinical data or unsupported privilege escalation before the relevant approved gates. Local synthetic fixtures, CI-ready checks and operational rehearsals are encouraged.
- Keep task IDs stable, update all links and graph edges when splitting a task, and preserve independent workstreams.
