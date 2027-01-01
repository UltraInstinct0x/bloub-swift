# bloub-swift roadmap

> Keep a tiny, deterministic avatar engine with an original visual identity, one portable contract and an optional native renderer. A host should be able to show its agent's state without owning animation machinery or paying the runtime cost of an animated view for every row.

Baseline: 2 January 2027 · main [672f86c](https://github.com/UltraInstinct0x/bloub-swift/commit/672f86ce8cb37cc30fabaa82872fd990a35b2fa4). README defines fourteen engine states, eight original silhouettes and six BotStatus mappings. The TypeScript and Foundation-only Swift engines share golden frames; the SwiftUI Canvas adapter is conditional in [swift/Package.swift](swift/Package.swift) and targets iOS/macOS 26. Linux engine tests already exist. Preserve the MIT credit in NOTICE and the repository's own design rights; no reproduction of another product's avatar/appearance.

## Keep the scope small

- [ ] B1 — Stabilize the portable contract and packaging.
    - Review root README install instructions versus the manifest under swift/, and identify a verified SwiftPM consumption path, tagged version or exact revision for hosts. Retain the existing FNV-1a identity seed/version so updates do not change a bot's look. Own: manifest, docs, engine API. Acceptance: one documented consumption example using the existing API and portable check; no dependency or new runtime.
- [ ] B2 — Bound the animated row cost.
    - Own: BloubUI lifecycle and Canvas / status pacing, not engine geometry. Audit TimelineView scheduling against visibility, inactive scene, Reduce Motion and still frame mode. Use BloubStill for lists/widgets where animation adds little; animate visible active items only when a host chooses. Preserve deterministic sample(t) and status semantics. Acceptance: one synthetic many-avatar scenario shows idle/hidden work settles and memory doesn't grow; record measured CPU/RAM and one Apple visual smoke only when renderer changes.
- [ ] B3 — Keep parity checks inexpensive and useful.
    - Own: golden/ tests, TypeScript engine and Swift engine. Retain the single shared numeric frame set; update only changed invariants and record generator provenance when deliberately regenerating. Reuse existing Linux `cd swift && swift test` and TypeScript focused checks; do not regenerate every image or run Apple snapshots for engine-only changes by default. Acceptance: changed engine behavior matches across languages, stable identity and no unbounded frame cache; native evidence separately marked pending if unavailable.
- [ ] B4 — Cut a small stable library release and stop.
    - Depends: B1–B3 as applicable. Record actual platform/API compatibility; review package/install footprint and optional PNG generation cost; leave still/avatar rendering to host. Keep zero new dependencies and no persistent frame/image database. Acceptance: named version/SHA, API and performance notes, relevant integrated checks, one representative native sample; no automatic host integration. Expand states/skins only on demonstrated user need, with original design.

## Development

Use Pi Roam Goal documents with the IDs above if assigning independent work; one agent owns each of core, renderer or docs, shared golden changes serialized. Reuse a single compatible toolchain/dependency cache and one worktree per active edit where available; cap heavy builds and Apple work to one at a time. Docs-only diffs need no compiler. For core work, use the already portable numeric contracts; reserve Apple compile/visual check for changed Apple UI and release checkpoints. Keep generated imagery opt-in and bounded. Measure peak RAM, incremental build SSD footprint, and visible/idle rendering cost on a fixed workload before changing budgets.

**Non-goals:** a general animation engine, a new visual design system, downloaded animation assets, full-time animations for all agents, app-specific runtime integration, or changes to the underlying seed without deliberate versioning. This file is a roadmap, not a competing live tracker. Check goals only after actual evidence.
