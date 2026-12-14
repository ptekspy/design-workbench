# Design Workbench

A fully open-source, source-first visual design and software development workbench with no first-party feature paywalls, mandatory commercial account or SaaS dependency. Design real semantic HTML/CSS and supported React/TypeScript source; collaborate and generate reviewable Git patches rather than disposable code export.

**Status:** Planning only · **Priority:** 2 · **Licence:** Apache-2.0

## Product target

A developer imports an existing typed React library, a designer changes layout in a CPU browser, another edits source, peers collaborate offline/reconnect, review a minimal patch, preserve handwritten logic, and run the same local/self-hosted features without a subscription.

## Technical constraints

TypeScript/pnpm; DOM/browser as CSS layout oracle, SVG/Canvas2D for vector overlays, no required WebGL or GPU; local-first, PostgreSQL for multi-user persistence. No AI/ML.

First-party local/team/admin features remain publicly available and self-hostable under Apache-2.0. No paid feature gates or compulsory telemetry. Apache-2.0 does not prohibit independent commercial forks; project governance establishes the commitment. Supported TSX/CSS subset only; unknown source is inert or read-only.

## Start here

- [Plan and parallel starting tasks](Plan/README.md)
- [Architecture and product contract](Plan/Architecture.md)
- [All 165 tasks](Plan/Tasks.md)
- [Contributor/agent workflow](Plan/Working-on-a-task.md)
- [Decision register](Plan/Decisions.md)
- [Release gates](Plan/Release-criteria.md)
- [Audit changes](Plan/Audit-changes.md)
- [Dependency graph](Plan/Dependencies.json)

The 32-epic plan is locally verifiable first, with hosting and deployment last. No features are implemented or verified yet. All code and future contributions are subject to the [licence](LICENSE) and [security policy](SECURITY.md).
