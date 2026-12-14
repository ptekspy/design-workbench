# E28-T8 · Implement shared code review and branch merge

[Plan](../../README.md) · [Tasks](../../Tasks.md) · [Contributor guide](../../Working-on-a-task.md) · [Architecture](../../Architecture.md) · [Decisions](../../Decisions.md) · [E28 · Collaboration and source reconciliation](../E28.md)

**Phase:** Local implementation and qualification · **Ownership:** `packages/collab,packages/source-sync` · **Kind:** engineering slice

- [ ] Complete and verified

## Deliverable and implementation boundary

Associate design checkpoints with Git revision and semantic diff; validate merged source and doc invariants.

This is a separately owned engineering slice. Keep the change bounded to the stated contract; use versioned fixtures for parallel producer/consumer work. Read the actual checkout first. The [architecture contract](../../Architecture.md) and [decision register](../../Decisions.md) are normative for this plan; a proposed module path is not a mandate to create redundant code.

## Readiness to start

- [E28-T3 · Implement collaborative source revision binding](../E28-Task-3-Implement-collaborative-source-revision-binding/E28-Task-3.md) — Concurrent source and visual changes to distinct properties merge.
- [E28-T4 · Implement conflict resolution UI and protocol](../E28-Task-4-Implement-conflict-resolution-UI-and-protocol/E28-Task-4.md) — Two conflicting color edits display both values and chosen resolution.
- [E28-T5 · Implement offline operation queue](../E28-Task-5-Implement-offline-operation-queue/E28-Task-5.md) — Two offline peers reconnect, converge and preserve own queued changes.
- [E1-T1 · Establish CPU reference workspace](../../E1-Workspace-and-product-foundations/E1-Task-1-Establish-CPU-reference-workspace/E1-Task-1.md) — Clean checkout serves an editable fixture on a software-rendered browser.
- [E25-T1 · Specify source ownership and editable subset](../../E25-Source-first-architecture-feasibility/E25-Task-1-Specify-source-ownership-and-editable-subset/E25-Task-1.md) — Button with static class, typed variant and opaque onClick maps to editable structure with preserved handler.
- [E25-T5 · Define source and document identity protocol](../../E25-Source-first-architecture-feasibility/E25-Task-5-Define-source-and-document-identity-protocol/E25-Task-5.md) — Renaming a source file preserves node identity after reviewed remap.

A verified contract or explicitly reviewed fixture is sufficient to start producer/consumer work where the implementation is not yet integrated. Record the fixture version and assumptions in your handoff. The start links above are hard prerequisites; integration links below must be real before completion.

## Integration prerequisites

- [E2-T1 · Define normalized scene graph](../../E2-Document-model-and-identity/E2-Task-1-Define-normalized-scene-graph/E2-Task-1.md) — Canonical JSON round-trips a nested responsive screen.
- [E25-T3 · Prove browser as layout oracle](../../E25-Source-first-architecture-feasibility/E25-Task-3-Prove-browser-as-layout-oracle/E25-Task-3.md) — Flex and grid fixtures match browser-measured geometry at three widths.
- [E25-T4 · Prove collaboration semantics before schema lock](../../E25-Source-first-architecture-feasibility/E25-Task-4-Prove-collaboration-semantics-before-schema-lock/E25-Task-4.md) — Three peers converge on same canonical document after shuffled delivery.
- [E25-T8 · Define sandbox threat model before preview](../../E25-Source-first-architecture-feasibility/E25-Task-8-Define-sandbox-threat-model-before-preview/E25-Task-8.md) — Untrusted imported component is parsed statically without executing scripts.
- [E25-T6 · Prove concurrent source edits and canvas edits](../../E25-Source-first-architecture-feasibility/E25-Task-6-Prove-concurrent-source-edits-and-canvas-edits/E25-Task-6.md) — Developer changes event handler while designer changes spacing; both survive.

## Implementation and test procedure

1. Identify the public interface or local module this task owns. Translate the deliverable into a typed contract, explicit state transitions or a bounded algorithm as appropriate. Write an independently specified fixture for the worked example before coding; preserve its inputs and expected result.
2. Implement the stated behavior: Associate design checkpoints with Git revision and semantic diff; validate merged source and doc invariants. Keep the public interface documented, error paths explicit, and code integrated into the actual product entry point or named test harness.
3. Run the positive scenario below; inspect durable output, state or observed behavior rather than merely checking a successful return. Run the failure scenario independently, verify prohibited side effects did not occur, and add regression coverage at the owning boundary.
4. Exercise the real integration prerequisites, run affected suites and compare the result to the reference journey. If this is a contract/proof task, publish the reviewed specification, fixtures, measured results and support limits; do not fabricate a production implementation.

## Worked example / independent oracle

**Input and expected result:** Branch with nonoverlapping design edits merges into reviewed source.

**Boundary input and expected result:** Conflicting component version cannot be silently accepted.

Capture exact fixture data, commands, revision and expected versus observed result. Where the contract is not yet settled, record the decision in the decision register and update contract fixtures before downstream implementation. Fixtures must not merely echo output generated by the system under test.

## Acceptance criteria

- [ ] Branch with nonoverlapping design edits merges into reviewed source.
- [ ] Conflicting component version cannot be silently accepted.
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

- [E19-T3 · Implement merge review and approvals](../../E19-Branching-review-and-version-control/E19-Task-3-Implement-merge-review-and-approvals/E19-Task-3.md)
- [E31-T1 · Run full design-to-code collaboration journey](../../E31-Production-ready-local-release/E31-Task-1-Run-full-design-to-code-collaboration-journey/E31-Task-1.md)
