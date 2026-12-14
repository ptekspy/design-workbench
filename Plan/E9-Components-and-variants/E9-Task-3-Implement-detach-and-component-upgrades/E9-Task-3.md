# E9-T3 · Implement detach and component upgrades

[Plan](../../README.md) · [Tasks](../../Tasks.md) · [Contributor guide](../../Working-on-a-task.md) · [Architecture](../../Architecture.md) · [Decisions](../../Decisions.md) · [E9 · Components and variants](../E9.md)

**Phase:** Local implementation and qualification · **Ownership:** `packages/components` · **Kind:** integration

- [ ] Complete and verified

## Deliverable and implementation boundary

Preserve effective values on detach and migrate instance overrides across compatible versions.

This is an integration envelope for the original plan. Reuse detailed task implementations; do not independently rebuild their interfaces or duplicate modules. Deliver the remaining original scope and the joined behavior. Read the actual checkout first. The [architecture contract](../../Architecture.md) and [decision register](../../Decisions.md) are normative for this plan; a proposed module path is not a mandate to create redundant code.

## Readiness to start

- [E1-T1 · Establish CPU reference workspace](../../E1-Workspace-and-product-foundations/E1-Task-1-Establish-CPU-reference-workspace/E1-Task-1.md) — Clean checkout serves an editable fixture on a software-rendered browser.
- [E25-T1 · Specify source ownership and editable subset](../../E25-Source-first-architecture-feasibility/E25-Task-1-Specify-source-ownership-and-editable-subset/E25-Task-1.md) — Button with static class, typed variant and opaque onClick maps to editable structure with preserved handler.
- [E25-T5 · Define source and document identity protocol](../../E25-Source-first-architecture-feasibility/E25-Task-5-Define-source-and-document-identity-protocol/E25-Task-5.md) — Renaming a source file preserves node identity after reviewed remap.

A verified contract or explicitly reviewed fixture is sufficient to start producer/consumer work where the implementation is not yet integrated. Record the fixture version and assumptions in your handoff. The start links above are hard prerequisites; integration links below must be real before completion.

## Integration prerequisites

- [E9-T2 · Implement variants and typed properties](../E9-Task-2-Implement-variants-and-typed-properties/E9-Task-2.md) — A button library exposes size, state and icon variations with consistent tokens.
- [E27-T2 · Parse component props and defaults](../../E27-Component-source-library-integration/E27-Task-2-Parse-component-props-and-defaults/E27-Task-2.md) — Variant prop union drives allowed visual states.
- [E27-T3 · Implement slots and children model](../../E27-Component-source-library-integration/E27-Task-3-Implement-slots-and-children-model/E27-Task-3.md) — Designer reorders supported children without modifying render callback.
- [E27-T4 · Implement variant and state previews](../../E27-Component-source-library-integration/E27-Task-4-Implement-variant-and-state-previews/E27-Task-4.md) — Button renders four state fixtures with no business API calls.
- [E9-T4 · Implement component instance override tracking](../E9-Task-4-Implement-component-instance-override-tracking/E9-Task-4.md) — Updating master preserves allowed local overrides.
- [E9-T5 · Implement component detach and reattach rules](../E9-Task-5-Implement-component-detach-and-reattach-rules/E9-Task-5.md) — Detached edit no longer affects original component.

## Implementation and test procedure

1. Identify the public interface or local module this task owns. Translate the deliverable into a typed contract, explicit state transitions or a bounded algorithm as appropriate. Write an independently specified fixture for the worked example before coding; preserve its inputs and expected result.
2. Implement the stated behavior: Preserve effective values on detach and migrate instance overrides across compatible versions. Keep the public interface documented, error paths explicit, and code integrated into the actual product entry point or named test harness.
3. Run the positive scenario below; inspect durable output, state or observed behavior rather than merely checking a successful return. Run the failure scenario independently, verify prohibited side effects did not occur, and add regression coverage at the owning boundary.
4. Exercise the real integration prerequisites, run affected suites and compare the result to the reference journey. If this is a contract/proof task, publish the reviewed specification, fixtures, measured results and support limits; do not fabricate a production implementation.

## Worked example / independent oracle

**Input and expected result:** Upgrade a library without losing intended instance-specific changes.

**Boundary input and expected result:** Incompatible property changes require a reviewed migration.

Capture exact fixture data, commands, revision and expected versus observed result. Where the contract is not yet settled, record the decision in the decision register and update contract fixtures before downstream implementation. Fixtures must not merely echo output generated by the system under test.

## Acceptance criteria

- [ ] Upgrade a library without losing intended instance-specific changes.
- [ ] Incompatible property changes require a reviewed migration.
- [ ] Public contract, regression tests and error behavior are documented; actual integration prerequisites pass. Any unsupported capabilities remain visibly unsupported.
- [ ] The relevant [release criteria](../../Release-criteria.md) and threat/safety constraints are met or explicitly identified as unverified. Do not check completion based only on a mocked or unexecuted test.

## Related work and ownership

- [E27-T2 · Parse component props and defaults](../../E27-Component-source-library-integration/E27-Task-2-Parse-component-props-and-defaults/E27-Task-2.md)
- [E27-T3 · Implement slots and children model](../../E27-Component-source-library-integration/E27-Task-3-Implement-slots-and-children-model/E27-Task-3.md)
- [E27-T4 · Implement variant and state previews](../../E27-Component-source-library-integration/E27-Task-4-Implement-variant-and-state-previews/E27-Task-4.md)

Coordinate with the owners above if scope overlaps. Detailed engineering slices own their features; integration envelopes own compatibility and end-to-end evidence. A related-work link is not a hard dependency.

## Evidence and handoff

- Revision / review: _pending_
- Commands and fixture IDs: _pending_
- Positive and negative observed results: _pending_
- Integration evidence, unresolved limits, and changed contract versions: _pending_

### Direct dependants (start or completion)

- [E10-T1 · Implement library publishing and versioning](../../E10-Design-system-governance/E10-Task-1-Implement-library-publishing-and-versioning/E10-Task-1.md)
- [E11-T1 · Parse and sanitize supported source](../../E11-HTML-and-CSS-source-ingestion/E11-Task-1-Parse-and-sanitize-supported-source/E11-Task-1.md)
- [E12-T1 · Implement semantic HTML/CSS generator](../../E12-TypeScript-and-React-code-generation/E12-Task-1-Implement-semantic-HTML-CSS-generator/E12-Task-1.md)
- [E14-T1 · Implement interaction state graph](../../E14-Prototype-interactions-and-accessibility/E14-Task-1-Implement-interaction-state-graph/E14-Task-1.md)
- [E31-T1 · Run full design-to-code collaboration journey](../../E31-Production-ready-local-release/E31-Task-1-Run-full-design-to-code-collaboration-journey/E31-Task-1.md)
