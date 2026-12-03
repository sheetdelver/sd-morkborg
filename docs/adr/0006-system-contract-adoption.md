# ADR-0006: System contract adoption

**Status:** Completed — published in Mörk Borg 1.1.0 against Core 0.24.0
**Date:** 2026-12-02

## Decision

Adopt Core ADR-0081 through public SDK contracts, retaining this system's rules,
source identities, UI and lifecycle ownership. The manifest declares kind system,
explicit native prerequisites and provider-linked packs where consumed. Native
minimum versions have no artificial upper ceiling; admission is not parity proof.

The native system remains morkborg >=6.0.0. Legacy `mork-borg` is retained as
a package alias, not an alternative native system ID. The four existing native
packs are essential. No optional provider or category is invented.
Attack/defence messages with multiple recorded Rolls explicitly request linked
presentation through flags.sheetDelver.diceSequence. Single-roll results and
unrelated actions retain existing behavior. Core stages animation; authoritative
rolls, visibility, spending, outcomes and server completion remain unchanged.
This optional presentation flag was introduced in UI 3.7/SDK 3.9; it does not itself
raise the existing UI floor. No unsupported death interpretation is added.

## Compatibility and publication

Core minimum **0.19.3 → 0.24.0**; module API minimum **1.5.0 → 1.8.0**;
UI API minimum **3.2.0 → 3.2.0**; roll API remains 1.0.0.
Core's SDK baseline changes 3.8→3.9; this module does not own an SDK version.
The application/system release version is unchanged. Supporting
[Core 0.24.0](https://github.com/sheetdelver/sheetdelver/releases/tag/v0.24.0)
was published on December 3, 2026; CI's pinned tag now exists. The earlier candidate
verification below remains historical evidence, distinct from validation against
the published toolchain. Module publication and unrelated rules work remain separate.
Older hosts must reject the new required module contract, not ignore prerequisites.
Publication, pushes, tags and stable release numbers require separate approval.

## Verification

All maintained Core module checks pass against an isolated candidate workspace
whose package metadata is 0.24.0, using this branch's actual SDK and tooling.
This includes manifest, import boundaries, typing, styling and entry bundling.
Actual archives also build successfully from isolated source copies, including
Shadowdark migration compilation. These are local candidate artifacts with
unchanged release versions, not publishable replacement releases.
Compatibility checks accept that candidate and reject the real 0.23.0 host as
intended. The actual Core package metadata and user configuration are unchanged.

All 19 source suites and maintained tooling tests pass. Combat action parity
checks verify linked multi-roll messages and unchanged single-roll behavior.
Core's linked-stage renderer has its own acceptance evidence; no live Foundry
combat or new module layout acceptance is claimed.

Updated manifest, compatibility assertions, CI/release pins, AGENTS, README,
architecture, changelog and owning audit index where present. CLAUDE delegates
to AGENTS. Local Markdown links and whitespace checks pass. Core public SDK/API,
UI, manifest and authoring guides already describe these contracts; this adoption
does not introduce further host exports. No remote CI, installed archive or live
Admin acceptance is claimed. Publication remains a separate authorized step.

## December 3 — released-host reconciliation

Core v0.24.0 is published. Against that exact tagged source, isolated module
contract checks (including typing and entry bundles), linked combat-action parity and presentation regressions,
and distributable archive packaging pass. Module release versions remain unchanged;
these verification archives are not published releases. Earlier full-suite and
operator evidence retains its recorded scope. This checkpoint does not repeat
all browser/native checks or claim new gameplay coverage.

Current architecture and agent guidance now agree with the manifest/workflow
requirements instead of describing the former host floor. Historical evidence
remains dated. No configuration, native document or running service was changed.

## Publication — December 3, 2026

[PR16](https://github.com/sheetdelver/sd-morkborg/pull/16) passed Node22 validation
and was squash-merged; its feature branch was removed. Module
[1.1.0](https://github.com/sheetdelver/sd-morkborg/releases/tag/v1.1.0) was published
at c9ab8c5 after exact-tag validation. The release contains the archive, SHA-256
checksum, catalog manifest and release history. Core 0.24.0 was published first.

The operator had confirmed the selected linked-dice review during coordinated
Core acceptance. Publication adds automated release evidence, not a new native
combat run or proof of system-wide parity. Additional inter-stage pause and the
other explicitly deferred mechanics remain outside this completed adoption.
