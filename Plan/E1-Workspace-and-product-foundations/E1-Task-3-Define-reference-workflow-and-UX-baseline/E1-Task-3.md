# E1-T3 · Define reference workflow and UX baseline

[Plan](../../README.md) · [Tasks](../../Tasks.md) · [Contributor guide](../../Working-on-a-task.md) · [Architecture](../../Architecture.md) · [Decisions](../../Decisions.md) · [E1 · Workspace and product foundations](../E1.md)

**Phase:** Architecture and feasibility · **Ownership:** `apps/editor,packages/contracts` · **Kind:** integration

- [ ] Complete and verified

## Deliverable and implementation boundary

Specify editor panels, selection, keyboard navigation, library and developer handoff with accessible interactions.

This is an integration envelope for the original plan. Reuse detailed task implementations; do not independently rebuild their interfaces or duplicate modules. Deliver the remaining original scope and the joined behavior. Read the actual checkout first. The [architecture contract](../../Architecture.md) and [decision register](../../Decisions.md) are normative for this plan; a proposed module path is not a mandate to create redundant code.

## Readiness to start

- None.

A verified contract or explicitly reviewed fixture is sufficient to start producer/consumer work where the implementation is not yet integrated. Record the fixture version and assumptions in your handoff. The start links above are hard prerequisites; integration links below must be real before completion.

## Integration prerequisites

- [E1-T1 · Establish CPU reference workspace](../E1-Task-1-Establish-CPU-reference-workspace/E1-Task-1.md) — Clean checkout serves an editable fixture on a software-rendered browser.
- [E1-T2 · Define design-to-code contract](../E1-Task-2-Define-design-to-code-contract/E1-Task-2.md) — Reference card has equivalent design and browser semantics.
- [E25-T1 · Specify source ownership and editable subset](../../E25-Source-first-architecture-feasibility/E25-Task-1-Specify-source-ownership-and-editable-subset/E25-Task-1.md) — Button with static class, typed variant and opaque onClick maps to editable structure with preserved handler.
- [E25-T3 · Prove browser as layout oracle](../../E25-Source-first-architecture-feasibility/E25-Task-3-Prove-browser-as-layout-oracle/E25-Task-3.md) — Flex and grid fixtures match browser-measured geometry at three widths.
- [E25-T4 · Prove collaboration semantics before schema lock](../../E25-Source-first-architecture-feasibility/E25-Task-4-Prove-collaboration-semantics-before-schema-lock/E25-Task-4.md) — Three peers converge on same canonical document after shuffled delivery.
- [E25-T5 · Define source and document identity protocol](../../E25-Source-first-architecture-feasibility/E25-Task-5-Define-source-and-document-identity-protocol/E25-Task-5.md) — Renaming a source file preserves node identity after reviewed remap.
- [E25-T7 · Define open-source governance charter](../../E25-Source-first-architecture-feasibility/E25-Task-7-Define-open-source-governance-charter/E25-Task-7.md) — Offline local and self-hosted enterprise features use the same public source and entitlement-free interfaces.
- [E25-T8 · Define sandbox threat model before preview](../../E25-Source-first-architecture-feasibility/E25-Task-8-Define-sandbox-threat-model-before-preview/E25-Task-8.md) — Untrusted imported component is parsed statically without executing scripts.

## Implementation and test procedure

1. Identify the public interface or local module this task owns. Translate the deliverable into a typed contract, explicit state transitions or a bounded algorithm as appropriate. Write an independently specified fixture for the worked example before coding; preserve its inputs and expected result.
2. Implement the stated behavior: Specify editor panels, selection, keyboard navigation, library and developer handoff with accessible interactions. Keep the public interface documented, error paths explicit, and code integrated into the actual product entry point or named test harness.
3. Run the positive scenario below; inspect durable output, state or observed behavior rather than merely checking a successful return. Run the failure scenario independently, verify prohibited side effects did not occur, and add regression coverage at the owning boundary.
4. Exercise the real integration prerequisites, run affected suites and compare the result to the reference journey. If this is a contract/proof task, publish the reviewed specification, fixtures, measured results and support limits; do not fabricate a production implementation.

## Worked example / independent oracle

**Input and expected result:** A reviewed journey and screenshot fixtures cover desktop and narrow viewport.

**Boundary input and expected result:** Keyboard-only and reduced-motion requirements are explicit.

Capture exact fixture data, commands, revision and expected versus observed result. Where the contract is not yet settled, record the decision in the decision register and update contract fixtures before downstream implementation. Fixtures must not merely echo output generated by the system under test.

## Acceptance criteria

- [ ] A reviewed journey and screenshot fixtures cover desktop and narrow viewport.
- [ ] Keyboard-only and reduced-motion requirements are explicit.
- [ ] Public contract, regression tests and error behavior are documented; actual integration prerequisites pass. Any unsupported capabilities remain visibly unsupported.
- [ ] The relevant [release criteria](../../Release-criteria.md) and threat/safety constraints are met or explicitly identified as unverified. Do not check completion based only on a mocked or unexecuted test.

## Related work and ownership

- [E25-T1 · Specify source ownership and editable subset](../../E25-Source-first-architecture-feasibility/E25-Task-1-Specify-source-ownership-and-editable-subset/E25-Task-1.md)
- [E25-T3 · Prove browser as layout oracle](../../E25-Source-first-architecture-feasibility/E25-Task-3-Prove-browser-as-layout-oracle/E25-Task-3.md)
- [E25-T4 · Prove collaboration semantics before schema lock](../../E25-Source-first-architecture-feasibility/E25-Task-4-Prove-collaboration-semantics-before-schema-lock/E25-Task-4.md)
- [E25-T5 · Define source and document identity protocol](../../E25-Source-first-architecture-feasibility/E25-Task-5-Define-source-and-document-identity-protocol/E25-Task-5.md)
- [E25-T7 · Define open-source governance charter](../../E25-Source-first-architecture-feasibility/E25-Task-7-Define-open-source-governance-charter/E25-Task-7.md)
- [E25-T8 · Define sandbox threat model before preview](../../E25-Source-first-architecture-feasibility/E25-Task-8-Define-sandbox-threat-model-before-preview/E25-Task-8.md)

Coordinate with the owners above if scope overlaps. Detailed engineering slices own their features; integration envelopes own compatibility and end-to-end evidence. A related-work link is not a hard dependency.

## Evidence and handoff

- Revision / review: _pending_
- Commands and fixture IDs: _pending_
- Positive and negative observed results: _pending_
- Integration evidence, unresolved limits, and changed contract versions: _pending_

### Direct dependants (start or completion)

- [E2-T1 · Define normalized scene graph](../../E2-Document-model-and-identity/E2-Task-1-Define-normalized-scene-graph/E2-Task-1.md)
- [E30-T1 · Build source preservation corpus](../../E30-Interchange-fidelity-and-CPU-qualification/E30-Task-1-Build-source-preservation-corpus/E30-Task-1.md)
- [E30-T2 · Build browser geometry and screenshot oracle](../../E30-Interchange-fidelity-and-CPU-qualification/E30-Task-2-Build-browser-geometry-and-screenshot-oracle/E30-Task-2.md)
- [E30-T3 · Implement SVG import safety and loss report](../../E30-Interchange-fidelity-and-CPU-qualification/E30-Task-3-Implement-SVG-import-safety-and-loss-report/E30-Task-3.md)
- [E30-T4 · Implement export determinism and artifact review](../../E30-Interchange-fidelity-and-CPU-qualification/E30-Task-4-Implement-export-determinism-and-artifact-review/E30-Task-4.md)
- [E30-T5 · Benchmark 100000-node CPU document](../../E30-Interchange-fidelity-and-CPU-qualification/E30-Task-5-Benchmark-100000-node-CPU-document/E30-Task-5.md)
- [E30-T6 · Benchmark simultaneous collaboration and source edits](../../E30-Interchange-fidelity-and-CPU-qualification/E30-Task-6-Benchmark-simultaneous-collaboration-and-source-edits/E30-Task-6.md)
- [E30-T7 · Verify local self-host operations](../../E30-Interchange-fidelity-and-CPU-qualification/E30-Task-7-Verify-local-self-host-operations/E30-Task-7.md)
- [E31-T1 · Run full design-to-code collaboration journey](../../E31-Production-ready-local-release/E31-Task-1-Run-full-design-to-code-collaboration-journey/E31-Task-1.md)
