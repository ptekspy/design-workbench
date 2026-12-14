# E6-T3 · Implement breakpoints and container queries

[Plan](../../README.md) · [Tasks](../../Tasks.md) · [Contributor guide](../../Working-on-a-task.md) · [Architecture](../../Architecture.md) · [Decisions](../../Decisions.md) · [E6 · Browser CSS layout and constraints](../E6.md)

**Phase:** Local implementation and qualification · **Ownership:** `packages/layout` · **Kind:** integration

- [ ] Complete and verified

## Deliverable and implementation boundary

Represent overrides with clear cascade, inheritance and device-independent preview.

This is an integration envelope for the original plan. Reuse detailed task implementations; do not independently rebuild their interfaces or duplicate modules. Deliver the remaining original scope and the joined behavior. Read the actual checkout first. The [architecture contract](../../Architecture.md) and [decision register](../../Decisions.md) are normative for this plan; a proposed module path is not a mandate to create redundant code.

## Readiness to start

- [E1-T1 · Establish CPU reference workspace](../../E1-Workspace-and-product-foundations/E1-Task-1-Establish-CPU-reference-workspace/E1-Task-1.md) — Clean checkout serves an editable fixture on a software-rendered browser.
- [E25-T1 · Specify source ownership and editable subset](../../E25-Source-first-architecture-feasibility/E25-Task-1-Specify-source-ownership-and-editable-subset/E25-Task-1.md) — Button with static class, typed variant and opaque onClick maps to editable structure with preserved handler.
- [E25-T5 · Define source and document identity protocol](../../E25-Source-first-architecture-feasibility/E25-Task-5-Define-source-and-document-identity-protocol/E25-Task-5.md) — Renaming a source file preserves node identity after reviewed remap.

A verified contract or explicitly reviewed fixture is sufficient to start producer/consumer work where the implementation is not yet integrated. Record the fixture version and assumptions in your handoff. The start links above are hard prerequisites; integration links below must be real before completion.

## Integration prerequisites

- [E6-T2 · Implement flex and grid editing](../E6-Task-2-Implement-flex-and-grid-editing/E6-Task-2.md) — Responsive card grid reflows correctly at three widths.
- [E26-T2 · Implement CSS box model inspector](../../E26-Browser-native-layout-and-semantic-editing/E26-Task-2-Implement-CSS-box-model-inspector/E26-Task-2.md) — Changing padding updates both DOM layout and source diff.
- [E26-T3 · Implement flex editing controls](../../E26-Browser-native-layout-and-semantic-editing/E26-Task-3-Implement-flex-editing-controls/E26-Task-3.md) — Reorder three items and change gap while preserving responsive behavior.
- [E26-T4 · Implement grid editing controls](../../E26-Browser-native-layout-and-semantic-editing/E26-Task-4-Implement-grid-editing-controls/E26-Task-4.md) — Changing one minmax track updates preview at two breakpoints.
- [E26-T5 · Implement responsive and container query editing](../../E26-Browser-native-layout-and-semantic-editing/E26-Task-5-Implement-responsive-and-container-query-editing/E26-Task-5.md) — A component shows mobile and wide variants from the same CSS source.
- [E6-T4 · Implement absolute and relative positioning controls](../E6-Task-4-Implement-absolute-and-relative-positioning-controls/E6-Task-4.md) — Editing top offset moves only intended element.

## Implementation and test procedure

1. Identify the public interface or local module this task owns. Translate the deliverable into a typed contract, explicit state transitions or a bounded algorithm as appropriate. Write an independently specified fixture for the worked example before coding; preserve its inputs and expected result.
2. Implement the stated behavior: Represent overrides with clear cascade, inheritance and device-independent preview. Keep the public interface documented, error paths explicit, and code integrated into the actual product entry point or named test harness.
3. Run the positive scenario below; inspect durable output, state or observed behavior rather than merely checking a successful return. Run the failure scenario independently, verify prohibited side effects did not occur, and add regression coverage at the owning boundary.
4. Exercise the real integration prerequisites, run affected suites and compare the result to the reference journey. If this is a contract/proof task, publish the reviewed specification, fixtures, measured results and support limits; do not fabricate a production implementation.

## Worked example / independent oracle

**Input and expected result:** A single design adapts across viewport and container sizes.

**Boundary input and expected result:** Ambiguous override order resolves deterministically and is inspectable.

Capture exact fixture data, commands, revision and expected versus observed result. Where the contract is not yet settled, record the decision in the decision register and update contract fixtures before downstream implementation. Fixtures must not merely echo output generated by the system under test.

## Acceptance criteria

- [ ] A single design adapts across viewport and container sizes.
- [ ] Ambiguous override order resolves deterministically and is inspectable.
- [ ] Public contract, regression tests and error behavior are documented; actual integration prerequisites pass. Any unsupported capabilities remain visibly unsupported.
- [ ] The relevant [release criteria](../../Release-criteria.md) and threat/safety constraints are met or explicitly identified as unverified. Do not check completion based only on a mocked or unexecuted test.

## Related work and ownership

- [E26-T2 · Implement CSS box model inspector](../../E26-Browser-native-layout-and-semantic-editing/E26-Task-2-Implement-CSS-box-model-inspector/E26-Task-2.md)
- [E26-T3 · Implement flex editing controls](../../E26-Browser-native-layout-and-semantic-editing/E26-Task-3-Implement-flex-editing-controls/E26-Task-3.md)
- [E26-T4 · Implement grid editing controls](../../E26-Browser-native-layout-and-semantic-editing/E26-Task-4-Implement-grid-editing-controls/E26-Task-4.md)
- [E26-T5 · Implement responsive and container query editing](../../E26-Browser-native-layout-and-semantic-editing/E26-Task-5-Implement-responsive-and-container-query-editing/E26-Task-5.md)

Coordinate with the owners above if scope overlaps. Detailed engineering slices own their features; integration envelopes own compatibility and end-to-end evidence. A related-work link is not a hard dependency.

## Evidence and handoff

- Revision / review: _pending_
- Commands and fixture IDs: _pending_
- Positive and negative observed results: _pending_
- Integration evidence, unresolved limits, and changed contract versions: _pending_

### Direct dependants (start or completion)

- [E8-T1 · Implement transform and resize tools](../../E8-Editing-interactions-and-history/E8-Task-1-Implement-transform-and-resize-tools/E8-Task-1.md)
- [E9-T1 · Implement component definitions and instances](../../E9-Components-and-variants/E9-Task-1-Implement-component-definitions-and-instances/E9-Task-1.md)
- [E11-T1 · Parse and sanitize supported source](../../E11-HTML-and-CSS-source-ingestion/E11-Task-1-Parse-and-sanitize-supported-source/E11-Task-1.md)
- [E12-T1 · Implement semantic HTML/CSS generator](../../E12-TypeScript-and-React-code-generation/E12-Task-1-Implement-semantic-HTML-CSS-generator/E12-Task-1.md)
- [E14-T1 · Implement interaction state graph](../../E14-Prototype-interactions-and-accessibility/E14-Task-1-Implement-interaction-state-graph/E14-Task-1.md)
- [E23-T1 · Build CPU-only benchmark corpus](../../E23-Performance-and-large-documents/E23-Task-1-Build-CPU-only-benchmark-corpus/E23-Task-1.md)
- [E31-T1 · Run full design-to-code collaboration journey](../../E31-Production-ready-local-release/E31-Task-1-Run-full-design-to-code-collaboration-journey/E31-Task-1.md)
