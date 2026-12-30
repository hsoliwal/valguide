# M3 evidence — public-place catalogue and QR-menu domain

**Pack:** `M3-EVIDENCE-PLACE-QR-001` · **Pass:** `P01` · **Captured:** `2026-12-23`

This repository hosts the proposed shared public-place/content architecture and reuses ValGuide’s existing QR and short-link substrate. It is a research and requirements deposit, not a claim that menu ordering or POS integrations are implemented.

## Evidence and implementation

The [P01 archive](./PlaceAtlas-M3-Evidence-P01.zip) is incomplete. The file at revision `4fd8e80` contains 10,809 bytes and lacks the ZIP central directory trailer. Keep the original file for comparison.

The [QR code package](../../../packages/core/features/qrcodes/README.md), [short-link schema](../../../packages/core/features/links/schema.ts) and [redirect handler](../../../apps/links/src/routes/s.$code.tsx) can be reviewed directly.

## Verified facts from this repository

ValGuide already has QR rendering/export, organization → tour → stop branding, short-link creation/resolution and open analytics. The inspected short-link enum does not yet include venue, table, menu or menu-item destinations. This pass does not introduce a parallel QR subsystem.

## Validation status

The committed ZIP blob is identical in #1 and the proposed correction. Its first three local entries (`README.md`, `architecture.md` and `claims.json`) pass their stored CRC checks. The fourth entry, `claims.md`, has lengths that disagree with its deflate stream. The missing central directory keeps the complete evidence pack unverified.

The original local result cannot establish the integrity of the committed bytes. To check the ZIP directory without extracting files or executing archive contents, run this from the repository root.

```sh
python3 -m zipfile -l docs/engineering/evidence/PlaceAtlas-M3-Evidence-P01.zip
```

This command fails on the P01 file. Before using a replacement, verify its length and SHA-256 against the original source record and review its contents in isolation. Full ValGuide CI, application tests, device scans, accessibility audits and POS sandbox tests remain separate checks.

## Evidence rules

Stable IDs are append-only. Corrections add new events with explicit supersession; they do not erase old evidence. Public deposits exclude secrets, private operator data, personal information and raw environment logs.
