# Design Workbench · revised enterprise implementation plan

[Plan](README.md) · [Tasks](Tasks.md) · [Contributor guide](Working-on-a-task.md) · [Architecture](Architecture.md) · [Decisions](Decisions.md) · [Dependency graph](Dependencies.json) · [Release criteria](Release-criteria.md) · [Audit changes](Audit-changes.md)

**32 epics · 165 tasks.** Priority 2. Product ambition is enterprise-scale; the 15-engineer / 12-month baseline is a planning assumption, not a validated effort estimate. No code is implemented yet.

## Reference journey

A developer imports an existing typed React library, a designer changes layout in a CPU browser, another edits source, peers collaborate offline/reconnect, review a minimal patch, preserve handwritten logic, and run the same local/self-hosted features without a subscription.

## Start parallel work

The following 9 tasks have no hard start dependencies. Several are independent architectural specifications and proof-of-feasibility experiments. Shared schema owners should agree fixtures before locking contracts. All start-ready items below are real separate outcomes, not artificially duplicated setup work.

- [E1-T1 · Establish CPU reference workspace](E1-Workspace-and-product-foundations/E1-Task-1-Establish-CPU-reference-workspace/E1-Task-1.md)
- [E1-T2 · Define design-to-code contract](E1-Workspace-and-product-foundations/E1-Task-2-Define-design-to-code-contract/E1-Task-2.md)
- [E1-T3 · Define reference workflow and UX baseline](E1-Workspace-and-product-foundations/E1-Task-3-Define-reference-workflow-and-UX-baseline/E1-Task-3.md)
- [E25-T1 · Specify source ownership and editable subset](E25-Source-first-architecture-feasibility/E25-Task-1-Specify-source-ownership-and-editable-subset/E25-Task-1.md)
- [E25-T3 · Prove browser as layout oracle](E25-Source-first-architecture-feasibility/E25-Task-3-Prove-browser-as-layout-oracle/E25-Task-3.md)
- [E25-T4 · Prove collaboration semantics before schema lock](E25-Source-first-architecture-feasibility/E25-Task-4-Prove-collaboration-semantics-before-schema-lock/E25-Task-4.md)
- [E25-T7 · Define open-source governance charter](E25-Source-first-architecture-feasibility/E25-Task-7-Define-open-source-governance-charter/E25-Task-7.md)
- [E25-T8 · Define sandbox threat model before preview](E25-Source-first-architecture-feasibility/E25-Task-8-Define-sandbox-threat-model-before-preview/E25-Task-8.md)
- [E25-T9 · Define local operational architecture and failure budgets](E25-Source-first-architecture-feasibility/E25-Task-9-Define-local-operational-architecture-and-failure-budgets/E25-Task-9.md)

Use the graph for start and completion readiness. Its hard start critical path is 13 task layers; full completion graph has 36 layers including integration and the terminal launch gate. Layers are not calendar estimates.

## Schedule and execution

[E25 · Source-first architecture feasibility](E25-Source-first-architecture-feasibility/E25.md) is an **early** architecture epic despite its later numeric identifier. Do not read epic IDs as schedule order. Early security, feasibility and operations design are required, while actual hosting/provisioning waits for the final epic.

| Month | Indicative checkpoint |
| --- | --- |
| 1 | Contracts, threat model, feasibility and independent fixtures |
| 2 | Foundational stores, identity, protocol and integration proofs |
| 3 | First end-to-end vertical slice; start domain work in parallel |
| 4 | Core semantics and error handling |
| 5 | Expanded domain and compatibility functionality |
| 6 | Local reference journey, persistence and recovery |
| 7 | Independent feature modules and interoperable interfaces |
| 8 | Collaboration/orchestration/operations and boundary coverage |
| 9 | Compatibility, migration and extension depth |
| 10 | Performance, security, failure and recovery verification |
| 11 | Complete local qualification, review, external approvals where applicable |
| 12 | Final approved staging, rollout and deployment only |

## Epic directory

| Epic | Tasks | Phase |
| --- | ---: | --- |
| [E1 · Workspace and product foundations](E1-Workspace-and-product-foundations/E1.md) | 3 | Architecture and feasibility |
| [E2 · Document model and identity](E2-Document-model-and-identity/E2.md) | 5 | Local implementation and qualification |
| [E3 · Viewport and canvas engine](E3-Viewport-and-canvas-engine/E3.md) | 5 | Local implementation and qualification |
| [E4 · Vector geometry and drawing](E4-Vector-geometry-and-drawing/E4.md) | 6 | Local implementation and qualification |
| [E5 · Typography and text editing](E5-Typography-and-text-editing/E5.md) | 5 | Local implementation and qualification |
| [E6 · Browser CSS layout and constraints](E6-Browser-CSS-layout-and-constraints/E6.md) | 4 | Local implementation and qualification |
| [E7 · Visual styling and assets](E7-Visual-styling-and-assets/E7.md) | 6 | Local implementation and qualification |
| [E8 · Editing interactions and history](E8-Editing-interactions-and-history/E8.md) | 5 | Local implementation and qualification |
| [E9 · Components and variants](E9-Components-and-variants/E9.md) | 5 | Local implementation and qualification |
| [E10 · Design system governance](E10-Design-system-governance/E10.md) | 5 | Local implementation and qualification |
| [E11 · HTML and CSS source ingestion](E11-HTML-and-CSS-source-ingestion/E11.md) | 5 | Local implementation and qualification |
| [E12 · TypeScript and React code generation](E12-TypeScript-and-React-code-generation/E12.md) | 5 | Local implementation and qualification |
| [E13 · Bidirectional source reconciliation](E13-Bidirectional-source-reconciliation/E13.md) | 3 | Local implementation and qualification |
| [E14 · Prototype interactions and accessibility](E14-Prototype-interactions-and-accessibility/E14.md) | 5 | Local implementation and qualification |
| [E15 · Local persistence and offline use](E15-Local-persistence-and-offline-use/E15.md) | 5 | Local implementation and qualification |
| [E16 · Collaboration data model](E16-Collaboration-data-model/E16.md) | 3 | Local implementation and qualification |
| [E17 · Realtime collaboration transport](E17-Realtime-collaboration-transport/E17.md) | 4 | Local implementation and qualification |
| [E18 · Organization identity and permissions](E18-Organization-identity-and-permissions/E18.md) | 5 | Local implementation and qualification |
| [E19 · Branching review and version control](E19-Branching-review-and-version-control/E19.md) | 4 | Local implementation and qualification |
| [E20 · Comments handoff and inspection](E20-Comments-handoff-and-inspection/E20.md) | 5 | Local implementation and qualification |
| [E21 · Extensibility and plugin boundaries](E21-Extensibility-and-plugin-boundaries/E21.md) | 4 | Local implementation and qualification |
| [E22 · Interchange and migration](E22-Interchange-and-migration/E22.md) | 4 | Local implementation and qualification |
| [E23 · Performance and large documents](E23-Performance-and-large-documents/E23.md) | 4 | Local implementation and qualification |
| [E24 · Security privacy and accessibility qualification](E24-Security-privacy-and-accessibility-qualification/E24.md) | 5 | Local implementation and qualification |
| [E25 · Source-first architecture feasibility](E25-Source-first-architecture-feasibility/E25.md) | 9 | Architecture and feasibility |
| [E26 · Browser-native layout and semantic editing](E26-Browser-native-layout-and-semantic-editing/E26.md) | 8 | Local implementation and qualification |
| [E27 · Component source library integration](E27-Component-source-library-integration/E27.md) | 10 | Local implementation and qualification |
| [E28 · Collaboration and source reconciliation](E28-Collaboration-and-source-reconciliation/E28.md) | 8 | Local implementation and qualification |
| [E29 · Design systems and fully open extensions](E29-Design-systems-and-fully-open-extensions/E29.md) | 7 | Local implementation and qualification |
| [E30 · Interchange fidelity and CPU qualification](E30-Interchange-fidelity-and-CPU-qualification/E30.md) | 7 | Local implementation and qualification |
| [E31 · Production-ready local release](E31-Production-ready-local-release/E31.md) | 3 | Local production readiness |
| [E32 · Hosting and production deployment](E32-Hosting-and-production-deployment/E32.md) | 3 | Final hosting and deployment |

## Product constraints

TypeScript/pnpm; DOM/browser as CSS layout oracle, SVG/Canvas2D for vector overlays, no required WebGL or GPU; local-first, PostgreSQL for multi-user persistence. No AI/ML.

First-party local/team/admin features remain publicly available and self-hostable under Apache-2.0. No paid feature gates or compulsory telemetry. Apache-2.0 does not prohibit independent commercial forks; project governance establishes the commitment. Supported TSX/CSS subset only; unknown source is inert or read-only.

Local qualification is [E31 · Production-ready local release](E31-Production-ready-local-release/E31.md); final hosting is [E32 · Hosting and production deployment](E32-Hosting-and-production-deployment/E32.md). Read [release criteria](Release-criteria.md) before making support claims.
