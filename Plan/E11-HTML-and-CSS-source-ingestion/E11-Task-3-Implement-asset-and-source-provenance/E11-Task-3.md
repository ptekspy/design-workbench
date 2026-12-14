# E11-T3 · Implement asset and source provenance

[Plan](../../README.md) · [Tasks](../../Tasks.md) · [Contributor guide](../../Working-on-a-task.md) · [Architecture](../../Architecture.md) · [Decisions](../../Decisions.md) · [E11 · HTML and CSS source ingestion](../E11.md)

**Phase:** Local implementation and qualification · **Ownership:** `packages/import-html` · **Kind:** integration

- [ ] Complete and verified

## Deliverable and implementation boundary

Track file and symbol origins, source ranges and external assets with license metadata.

This is an integration envelope for the original plan. Reuse detailed task implementations; do not independently rebuild their interfaces or duplicate modules. Deliver the remaining original scope and the joined behavior. Read the actual checkout first. The [architecture contract](../../Architecture.md) and [decision register](../../Decisions.md) are normative for this plan; a proposed module path is not a mandate to create redundant code.

## Readiness to start

- [E1-T1 · Establish CPU reference workspace](../../E1-Workspace-and-product-foundations/E1-Task-1-Establish-CPU-reference-workspace/E1-Task-1.md) — Clean checkout serves an editable fixture on a software-rendered browser.
- [E25-T1 · Specify source ownership and editable subset](../../E25-Source-first-architecture-feasibility/E25-Task-1-Specify-source-ownership-and-editable-subset/E25-Task-1.md) — Button with static class, typed variant and opaque onClick maps to editable structure with preserved handler.
- [E25-T5 · Define source and document identity protocol](../../E25-Source-first-architecture-feasibility/E25-Task-5-Define-source-and-document-identity-protocol/E25-Task-5.md) — Renaming a source file preserves node identity after reviewed remap.

A verified contract or explicitly reviewed fixture is sufficient to start producer/consumer work where the implementation is not yet integrated. Record the fixture version and assumptions in your handoff. The start links above are hard prerequisites; integration links below must be real before completion.

## Integration prerequisites

- [E11-T2 · Map cascade and layout to model](../E11-Task-2-Map-cascade-and-layout-to-model/E11-Task-2.md) — Import/export maintains the measured layout across viewport fixtures.
- [E27-T1 · Index TypeScript project and module graph](../../E27-Component-source-library-integration/E27-Task-1-Index-TypeScript-project-and-module-graph/E27-Task-1.md) — Workspace imports a package via path alias and locates correct source.
- [E27-T5 · Support Tailwind static class editing](../../E27-Component-source-library-integration/E27-Task-5-Support-Tailwind-static-class-editing/E27-Task-5.md) — Change px-2 to px-3 without removing custom class.
- [E27-T6 · Support CSS Modules and scoped styles](../../E27-Component-source-library-integration/E27-Task-6-Support-CSS-Modules-and-scoped-styles/E27-Task-6.md) — Edit styles.button padding in original module with deterministic patch.
- [E27-T7 · Support CSS variables and design token bindings](../../E27-Component-source-library-integration/E27-Task-7-Support-CSS-variables-and-design-token-bindings/E27-Task-7.md) — Change token once and all linked components preview correctly.
- [E27-T8 · Implement Storybook story ingestion](../../E27-Component-source-library-integration/E27-Task-8-Implement-Storybook-story-ingestion/E27-Task-8.md) — Existing Button stories appear as editable prop fixtures.
- [E11-T4 · Implement HTML sanitization and source preservation](../E11-Task-4-Implement-HTML-sanitization-and-source-preservation/E11-Task-4.md) — Static HTML maps into editable semantic nodes.
- [E11-T5 · Implement CSS cascade provenance](../E11-Task-5-Implement-CSS-cascade-provenance/E11-Task-5.md) — Inspector shows winning rule at mobile and desktop widths.

## Implementation and test procedure

1. Identify the public interface or local module this task owns. Translate the deliverable into a typed contract, explicit state transitions or a bounded algorithm as appropriate. Write an independently specified fixture for the worked example before coding; preserve its inputs and expected result.
2. Implement the stated behavior: Track file and symbol origins, source ranges and external assets with license metadata. Keep the public interface documented, error paths explicit, and code integrated into the actual product entry point or named test harness.
3. Run the positive scenario below; inspect durable output, state or observed behavior rather than merely checking a successful return. Run the failure scenario independently, verify prohibited side effects did not occur, and add regression coverage at the owning boundary.
4. Exercise the real integration prerequisites, run affected suites and compare the result to the reference journey. If this is a contract/proof task, publish the reviewed specification, fixtures, measured results and support limits; do not fabricate a production implementation.

## Worked example / independent oracle

**Input and expected result:** Editor links each supported node to original source location.

**Boundary input and expected result:** Missing or conflicting assets are not fetched without permission.

Capture exact fixture data, commands, revision and expected versus observed result. Where the contract is not yet settled, record the decision in the decision register and update contract fixtures before downstream implementation. Fixtures must not merely echo output generated by the system under test.

## Acceptance criteria

- [ ] Editor links each supported node to original source location.
- [ ] Missing or conflicting assets are not fetched without permission.
- [ ] Public contract, regression tests and error behavior are documented; actual integration prerequisites pass. Any unsupported capabilities remain visibly unsupported.
- [ ] The relevant [release criteria](../../Release-criteria.md) and threat/safety constraints are met or explicitly identified as unverified. Do not check completion based only on a mocked or unexecuted test.

## Related work and ownership

- [E27-T1 · Index TypeScript project and module graph](../../E27-Component-source-library-integration/E27-Task-1-Index-TypeScript-project-and-module-graph/E27-Task-1.md)
- [E27-T5 · Support Tailwind static class editing](../../E27-Component-source-library-integration/E27-Task-5-Support-Tailwind-static-class-editing/E27-Task-5.md)
- [E27-T6 · Support CSS Modules and scoped styles](../../E27-Component-source-library-integration/E27-Task-6-Support-CSS-Modules-and-scoped-styles/E27-Task-6.md)
- [E27-T7 · Support CSS variables and design token bindings](../../E27-Component-source-library-integration/E27-Task-7-Support-CSS-variables-and-design-token-bindings/E27-Task-7.md)
- [E27-T8 · Implement Storybook story ingestion](../../E27-Component-source-library-integration/E27-Task-8-Implement-Storybook-story-ingestion/E27-Task-8.md)

Coordinate with the owners above if scope overlaps. Detailed engineering slices own their features; integration envelopes own compatibility and end-to-end evidence. A related-work link is not a hard dependency.

## Evidence and handoff

- Revision / review: _pending_
- Commands and fixture IDs: _pending_
- Positive and negative observed results: _pending_
- Integration evidence, unresolved limits, and changed contract versions: _pending_

### Direct dependants (start or completion)

- [E12-T1 · Implement semantic HTML/CSS generator](../../E12-TypeScript-and-React-code-generation/E12-Task-1-Implement-semantic-HTML-CSS-generator/E12-Task-1.md)
- [E22-T1 · Implement SVG and raster exports](../../E22-Interchange-and-migration/E22-Task-1-Implement-SVG-and-raster-exports/E22-Task-1.md)
- [E31-T1 · Run full design-to-code collaboration journey](../../E31-Production-ready-local-release/E31-Task-1-Run-full-design-to-code-collaboration-journey/E31-Task-1.md)
