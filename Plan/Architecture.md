# Architecture and product contract

[Plan](README.md) · [Tasks](Tasks.md) · [Contributor guide](Working-on-a-task.md) · [Architecture](Architecture.md) · [Decisions](Decisions.md)

## Product promise

A fully open-source, source-first visual design and software development workbench with no first-party feature paywalls, mandatory commercial account or SaaS dependency. Design real semantic HTML/CSS and supported React/TypeScript source; collaborate and generate reviewable Git patches rather than disposable code export.

## Core system boundaries

TSX/CSS AST and source bindings / replicated semantic document / real browser layout / vector editor overlays / local journal / sync protocol / Git patch transaction / open self-host operations. Early proofs constrain schema before editor expansion.

Keep cross-boundary messages versioned, with stable IDs, explicit authority and capability checks. Use the actual host constraints, avoid unsupported platform claims and publish an ADR with fixtures for every foundational choice. Contract examples below are proposals that the owner tasks must validate; they are not working API responses.

## Illustrative contract fixture

```text
source binding: {"nodeId":"n1","file":"src/Button.tsx","baseHash":"fixture","anchor":"Button/className","ownedProperties":["padding"],"opaqueExpressions":["onClick"]}; op: {"id":"a:1","base":"r1","node":"n1","property":"padding","value":"12px"}.
```

## Reference journey

A developer imports an existing typed React library, a designer changes layout in a CPU browser, another edits source, peers collaborate offline/reconnect, review a minimal patch, preserve handwritten logic, and run the same local/self-hosted features without a subscription.

## Trust boundaries and limits

TypeScript/pnpm; DOM/browser as CSS layout oracle, SVG/Canvas2D for vector overlays, no required WebGL or GPU; local-first, PostgreSQL for multi-user persistence. No AI/ML.

First-party local/team/admin features remain publicly available and self-hostable under Apache-2.0. No paid feature gates or compulsory telemetry. Apache-2.0 does not prohibit independent commercial forks; project governance establishes the commitment. Supported TSX/CSS subset only; unknown source is inert or read-only.

No arbitrary React lossless roundtrip claim; no code execution from untrusted import. No closed required first-party service or paid-only enterprise functionality.

## Implementation order

Start with the independent feasibility and security contracts in [E25 · Source-first architecture feasibility](E25-Source-first-architecture-feasibility/E25.md). They constrain the existing original feature epics and detailed work packages. Shared contract owners publish deterministic fixture revisions so independent contributors can develop simultaneously. Do not commit to a major model until its feasibility proof has passed. Where a proof fails, document the limitation, revisit scope and reject false claims. Operational design, data recovery and security are local engineering from the beginning; provisioning, hosted staging and production promotion are solely in the last epic.

## Provisional non-functional requirements

100,000 document nodes on declared CPU reference; initially target p95 pointer-to-visible change <=100ms for supported viewport operations and <2GB browser memory, calibrate using evidence. 50 simulated collaborators; converge and preserve source after conflicts.

Record reference CPU, RAM, disk, kernel/browser/runtime versions, fixture seed, test commands and raw results. A target is not a demonstrated result. Revise thresholds via reviewed ADR with rationale, not by silently reducing benchmark size or dropping failures.

## Failure semantics

Prefer explicit unsupported, conflict, stale, denied, unknown and recoverable-error states over fabricated success. Persist evidence and preserve previously valid state. Use independent oracles and fault injection. No live regulated data or real payment/clinical action until independently authorized for precise scope.
