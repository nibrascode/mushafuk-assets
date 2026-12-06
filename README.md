# qcf-v4 — Madinah Mushaf 1440/1441 page fonts (staging copy for Mushafuk)

604 page fonts `qcf-v4/p1.woff2` … `qcf-v4/p604.woff2` (48.6 MB) for the "Mədinə Mushafı (1440)" edition of the
Mushafuk app (nihomaho9-ui/mushafuk-app, `scripts/patch-editions-v4.cjs`).

- What: KFGQPC "QCF4"/QPC V4 glyph fonts (King Fahd Glorious Qur'an Printing Complex, new Madinah print 1440/1441 AH,
  calligraphy of Uthman Taha), one font per mushaf page, COLR colour fonts. Font name table: "King Fahad Complex,
  All rights reserved." Version 1.000, June 6, 2025.
- Same files as the QPC V4 font published by the Quranic Universal Library (qul.tarteel.ai/resources/font/qpc-v4-tajweed-font)
  and served by Quran.com (verses.quran.foundation/fonts/quran/hafs/v4/colrv1/woff2/pN.woff2), downloaded 2026-12-06.
- Glyph code points and line layout are the same as QCF V2 (1421), so the app reuses its 1421 page data.
- Not modified. SHA-256 of every file: `SHA256SUMS`.

Intended final location: nibrascode/mushafuk-assets, branch `qcf-files-v4`, folder `qcf-v4/` (same pattern as
`qcf-files-v1` and `qcf-files-hafs-v1`). This branch is only a staging fallback until that mirror exists.
