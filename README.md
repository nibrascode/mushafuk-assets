# unicode-amiri-kitab-v1 — Amiri Quran and Kitab editions for Mushafuk

Files for the "Amiri Quran" (`am/`) and "Kitab" (`kt/`) mushaf editions of the Mushafuk app (nihomaho9-ui/mushafuk-app,
`scripts/patch-editions-amkt.cjs`). Each folder is downloaded once when the user picks that edition, then used offline.

- `am/AmiriQuran.woff2`: Amiri Quran 1.003 from https://github.com/aliftype/amiri (`fonts/AmiriQuran.ttf`, commit d3d0c5c),
  repackaged as WOFF2 (glyphs, tables and names unchanged). Copyright 2010-2022 The Amiri Project Authors.
  SIL Open Font License 1.1 (`am/OFL.txt`).
- `kt/Kitab-Regular.woff2`: Kitab Regular 1.000 from https://github.com/nuqayah/kitab-font (`Kitab-Regular.ttf`, commit 28448dc),
  repackaged as WOFF2 (glyphs, tables and names unchanged). Copyright (c) 2004-2011 SIL International, with Reserved Font Names
  "Scheherazade" and "SIL"; Copyright (c) 2019-2020 The Katib Project Authors. SIL Open Font License 1.1 (`kt/OFL.txt`).
- `*/yazi-pages.json`, `yazi-words.json`, `yazi-ayahs.json` (identical in both folders): 604 pages x 15 lines of Unicode text in the
  app's page format, the same 1421 Madinah layout and word mapping as the Digital Khatt edition (`unicode-dk2-v1`). Text = the
  DigitalKhatt `quran_text_madina` text (MIT) with Unicode-standard encoding for these fonts (CGJ removed + NFC, rub-el-hizb + no-break
  space, U+06EA imala, U+06E5 small waw). Built by `scripts/unicode/build-amkt-data.py`; all 77,629 words verified against KFGQPC
  Hafs and Tanzil (`overrides/editions/amkt/VERIFY-TEXT.txt` in the app repo).

SHA-256 of every file: `SHA256SUMS`. Served via jsDelivr (`cdn.jsdelivr.net/gh/nibrascode/mushafuk-assets@unicode-amiri-kitab-v1/{am,kt}/`)
with raw.githubusercontent.com as fallback.
