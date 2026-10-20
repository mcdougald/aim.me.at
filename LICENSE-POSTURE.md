# License posture — aim.me.at

## Inbound (references studied)

Record every reference repository studied for this product, its license class,
and the rule applied:

- **AGPL/GPL** — ideas-only clean-room: describe the pattern, rebuild it; never
  port code, markup, or styles.
- **FSL** — only ≥2-year-old converted (Apache-2.0) versions may be ported.
- **SSPL / Elastic / BUSL / Commons-Clause** — study UX at most.
- **MIT/Apache/BSD** — portable with attribution preserved + a differentiation
  delta recorded in DIFFERENTIATION.md.

| Reference | License | Rule applied |
|---|---|---|
| _(fill per adoption — the Phase 9 ledger renders here)_ | | |

## Outbound (this repo)

**me.at Source-Available License 1.0** (`LicenseRef-MeAt-SAL-1.0`), the
fleet default (owner directive 2026-09-14, superseding ADR-002's FSL-1.1-ALv2):
all rights reserved; source readable for evaluation; production, self-hosting,
and redistribution by written commercial license only; no open-source
conversion. There is no per-repo opt-out. Never MIT/permissive for the core.
`ee/` is proprietary (see ee/LICENSE.md). Contributions are assigned to the
licensor (see CLA.md). Counsel review before this repo's first public flip.
