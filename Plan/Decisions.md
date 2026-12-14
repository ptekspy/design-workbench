# Decision register

[Plan](README.md) · [Tasks](Tasks.md) · [Contributor guide](Working-on-a-task.md) · [Architecture](Architecture.md) · [Decisions](Decisions.md)

## Accepted product direction

A fully open-source, source-first visual design and software development workbench with no first-party feature paywalls, mandatory commercial account or SaaS dependency. Design real semantic HTML/CSS and supported React/TypeScript source; collaborate and generate reviewable Git patches rather than disposable code export.

First-party local/team/admin features remain publicly available and self-hostable under Apache-2.0. No paid feature gates or compulsory telemetry. Apache-2.0 does not prohibit independent commercial forks; project governance establishes the commitment. Supported TSX/CSS subset only; unknown source is inert or read-only.

These constraints supersede the previous plan where it conflicts. Engineering implementation choices remain proposals until reviewed. The new early contract epic [E25 · Source-first architecture feasibility](E25-Source-first-architecture-feasibility/E25.md) owns feasibility and formal interfaces.

## D1 · Canonical model versus browser layout

**Open for engineering verification.** Specify how semantic CSS and editable geometry coexist; use browser-measured fixtures as oracle.

Owner: [E1-T1 · Establish CPU reference workspace](E1-Workspace-and-product-foundations/E1-Task-1-Establish-CPU-reference-workspace/E1-Task-1.md). Record accepted decision, rationale, fixtures, evidence, date and reviewers before adopting shared interfaces.
## D2 · Collaboration algorithm

**Open for engineering verification.** Choose CRDT or OT after randomized convergence, move and undo tests.

Owner: [E16-T1 · Choose and prove convergence model](E16-Collaboration-data-model/E16-Task-1-Choose-and-prove-convergence-model/E16-Task-1.md). Record accepted decision, rationale, fixtures, evidence, date and reviewers before adopting shared interfaces.
## D3 · Code ownership and round trip

**Open for engineering verification.** Define supported TSX subset, generated regions, unsupported expressions and conflict UX.

Owner: [E13-T1 · Implement supported TSX/CSS parser](E13-Bidirectional-source-reconciliation/E13-Task-1-Implement-supported-TSX-CSS-parser/E13-Task-1.md). Record accepted decision, rationale, fixtures, evidence, date and reviewers before adopting shared interfaces.
## D4 · External design file compatibility

**Open for engineering verification.** Choose only legally available documented interchange formats; record loss matrix.

Owner: [E22-T1 · Implement SVG and raster exports](E22-Interchange-and-migration/E22-Task-1-Implement-SVG-and-raster-exports/E22-Task-1.md). Record accepted decision, rationale, fixtures, evidence, date and reviewers before adopting shared interfaces.
## D5 · CPU rendering budget

**Open for engineering verification.** Agree reference host, document size and responsiveness budgets from measurements.

Owner: [E23-T1 · Build CPU-only benchmark corpus](E23-Performance-and-large-documents/E23-Task-1-Build-CPU-only-benchmark-corpus/E23-Task-1.md). Record accepted decision, rationale, fixtures, evidence, date and reviewers before adopting shared interfaces.

## Cross-cutting open decisions

- Reference VM capabilities and benchmark hardware; capture actual evidence before claiming support.
- Shared contract versioning, schema migrations and data retention/recovery targets; decide early with domain owners.
- Final production provider and hosting region; defer procurement and provisioning until the terminal deployment epic.
- For regulated projects, qualified independent approval of scope, interfaces, safety, privacy and operational responsibilities; never substitute agent judgement for required approval.
