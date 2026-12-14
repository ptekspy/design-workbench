# E31-T1 · Run full design-to-code collaboration journey

[Plan](../../README.md) · [Tasks](../../Tasks.md) · [Contributor guide](../../Working-on-a-task.md) · [Architecture](../../Architecture.md) · [Decisions](../../Decisions.md) · [E31 · Production-ready local release](../E31.md)

**Phase:** Local production readiness · **Ownership:** `release,docs` · **Kind:** integration

- [ ] Complete and verified

## Deliverable and implementation boundary

Execute reference scenario on CPU-only browsers with real storage and generated code build.

This is an integration envelope for the original plan. Reuse detailed task implementations; do not independently rebuild their interfaces or duplicate modules. Deliver the remaining original scope and the joined behavior. Read the actual checkout first. The [architecture contract](../../Architecture.md) and [decision register](../../Decisions.md) are normative for this plan; a proposed module path is not a mandate to create redundant code.

## Readiness to start

All implementation and qualification tasks in the preceding epics must be complete. The [dependency graph](../../Dependencies.json) enumerates every prerequisite.

- [E1 · Workspace and product foundations](../../E1-Workspace-and-product-foundations/E1.md)
- [E2 · Document model and identity](../../E2-Document-model-and-identity/E2.md)
- [E3 · Viewport and canvas engine](../../E3-Viewport-and-canvas-engine/E3.md)
- [E4 · Vector geometry and drawing](../../E4-Vector-geometry-and-drawing/E4.md)
- [E5 · Typography and text editing](../../E5-Typography-and-text-editing/E5.md)
- [E6 · Browser CSS layout and constraints](../../E6-Browser-CSS-layout-and-constraints/E6.md)
- [E7 · Visual styling and assets](../../E7-Visual-styling-and-assets/E7.md)
- [E8 · Editing interactions and history](../../E8-Editing-interactions-and-history/E8.md)
- [E9 · Components and variants](../../E9-Components-and-variants/E9.md)
- [E10 · Design system governance](../../E10-Design-system-governance/E10.md)
- [E11 · HTML and CSS source ingestion](../../E11-HTML-and-CSS-source-ingestion/E11.md)
- [E12 · TypeScript and React code generation](../../E12-TypeScript-and-React-code-generation/E12.md)
- [E13 · Bidirectional source reconciliation](../../E13-Bidirectional-source-reconciliation/E13.md)
- [E14 · Prototype interactions and accessibility](../../E14-Prototype-interactions-and-accessibility/E14.md)
- [E15 · Local persistence and offline use](../../E15-Local-persistence-and-offline-use/E15.md)
- [E16 · Collaboration data model](../../E16-Collaboration-data-model/E16.md)
- [E17 · Realtime collaboration transport](../../E17-Realtime-collaboration-transport/E17.md)
- [E18 · Organization identity and permissions](../../E18-Organization-identity-and-permissions/E18.md)
- [E19 · Branching review and version control](../../E19-Branching-review-and-version-control/E19.md)
- [E20 · Comments handoff and inspection](../../E20-Comments-handoff-and-inspection/E20.md)
- [E21 · Extensibility and plugin boundaries](../../E21-Extensibility-and-plugin-boundaries/E21.md)
- [E22 · Interchange and migration](../../E22-Interchange-and-migration/E22.md)
- [E23 · Performance and large documents](../../E23-Performance-and-large-documents/E23.md)
- [E24 · Security privacy and accessibility qualification](../../E24-Security-privacy-and-accessibility-qualification/E24.md)
- [E25 · Source-first architecture feasibility](../../E25-Source-first-architecture-feasibility/E25.md)
- [E26 · Browser-native layout and semantic editing](../../E26-Browser-native-layout-and-semantic-editing/E26.md)
- [E27 · Component source library integration](../../E27-Component-source-library-integration/E27.md)
- [E28 · Collaboration and source reconciliation](../../E28-Collaboration-and-source-reconciliation/E28.md)
- [E29 · Design systems and fully open extensions](../../E29-Design-systems-and-fully-open-extensions/E29.md)
- [E30 · Interchange fidelity and CPU qualification](../../E30-Interchange-fidelity-and-CPU-qualification/E30.md)

A verified contract or explicitly reviewed fixture is sufficient to start producer/consumer work where the implementation is not yet integrated. Record the fixture version and assumptions in your handoff. The start links above are hard prerequisites; integration links below must be real before completion.

## Integration prerequisites

- None.

## Implementation and test procedure

1. Identify the public interface or local module this task owns. Translate the deliverable into a typed contract, explicit state transitions or a bounded algorithm as appropriate. Write an independently specified fixture for the worked example before coding; preserve its inputs and expected result.
2. Implement the stated behavior: Execute reference scenario on CPU-only browsers with real storage and generated code build. Keep the public interface documented, error paths explicit, and code integrated into the actual product entry point or named test harness.
3. Run the positive scenario below; inspect durable output, state or observed behavior rather than merely checking a successful return. Run the failure scenario independently, verify prohibited side effects did not occur, and add regression coverage at the owning boundary.
4. Exercise the real integration prerequisites, run affected suites and compare the result to the reference journey. If this is a contract/proof task, publish the reviewed specification, fixtures, measured results and support limits; do not fabricate a production implementation.

## Worked example / independent oracle

**Input and expected result:** Two collaborators merge design edits and developer changes with matching preview.

**Boundary input and expected result:** Conflicts, offline loss and unsupported source show correct recovery.

Capture exact fixture data, commands, revision and expected versus observed result. Where the contract is not yet settled, record the decision in the decision register and update contract fixtures before downstream implementation. Fixtures must not merely echo output generated by the system under test.

## Acceptance criteria

- [ ] Two collaborators merge design edits and developer changes with matching preview.
- [ ] Conflicts, offline loss and unsupported source show correct recovery.
- [ ] Public contract, regression tests and error behavior are documented; actual integration prerequisites pass. Any unsupported capabilities remain visibly unsupported.
- [ ] The relevant [release criteria](../../Release-criteria.md) and threat/safety constraints are met or explicitly identified as unverified. Do not check completion based only on a mocked or unexecuted test.

## Related work and ownership

- None.

Coordinate with the owners above if scope overlaps. Detailed engineering slices own their features; integration envelopes own compatibility and end-to-end evidence. A related-work link is not a hard dependency.

## Evidence and handoff

- Revision / review: _pending_
- Commands and fixture IDs: _pending_
- Positive and negative observed results: _pending_
- Integration evidence, unresolved limits, and changed contract versions: _pending_

### Direct dependants (start or completion)

- [E31-T2 · Freeze support and quality gates](../E31-Task-2-Freeze-support-and-quality-gates/E31-Task-2.md)
