# M3 evidence — public-place catalogue and QR-menu domain

**Pack:** `M3-EVIDENCE-PLACE-QR-001` · **Pass:** `P01` · **Captured:** `2026-12-23`

This repository hosts the proposed shared public-place/content architecture and reuses ValGuide’s existing QR and short-link substrate. It is a research and requirements deposit, not a claim that menu ordering or POS integrations are implemented.

## Evidence artefacts

- [Complete evidence archive](./PlaceAtlas-M3-Evidence-P01.zip) — source register, requirements, architecture, claims, test plan/results, append-only event log, JSON registries, SHA-256 manifest, verifier, Mermaid sources, SVG and PNG diagrams.
- Existing implementation: [QR code package](../../../../packages/core/features/qrcodes/README.md), [short-link schema](../../../../packages/core/features/links/schema.ts), [short-link redirect](../../../../apps/links/src/routes/s.$code.tsx).

## Verified facts from this repository

ValGuide already has QR rendering/export, organization → tour → stop branding, short-link creation/resolution and open analytics. The inspected short-link enum does not yet include venue, table, menu or menu-item destinations. This pass does not introduce a parallel QR subsystem.

## Validation status

The evidence-pack integrity test passes locally. Full ValGuide CI, application tests, physical device scans, accessibility audits and POS sandbox tests are separate gates and are not marked as passed. The repository declares Node `>=24`; the standalone evidence verifier ran under Node `v22.16.0`.

## Reproduce the evidence check

```sh
unzip -o docs/engineering/evidence/PlaceAtlas-M3-Evidence-P01.zip -d .
cd docs/engineering/evidence
node --test tooling/verify-evidence.test.mjs
```

## Evidence rules

Stable IDs are append-only. Corrections add new events with explicit supersession; they do not erase old evidence. Public deposits exclude secrets, private operator data, personal information and raw environment logs.
