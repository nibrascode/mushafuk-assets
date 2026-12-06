# unicode-dk2-v1 — Digital Khatt V2 (New Madina) edition for Mushafuk

Files for the "Digital Khatt" mushaf edition of the Mushafuk app (nihomaho9-ui/mushafuk-app,
`scripts/patch-editions-unicode.cjs`). Downloaded once when the user picks the edition, then used offline.

- `dk2/DigitalKhattNewMadina-VF.woff2` (152 KB): DigitalKhatt New Madina, portable OpenType build from
  DigitalKhatt/typesetting release `fonts-v0.1.0` (source: https://github.com/DigitalKhatt/madinafont).
  Copyright (c) 2020-2024 Amine Anane, Copyright © 2024 Tarteel Inc. Licensed under the SIL Open Font License 1.1
  (`dk2/OFL.txt`, also in the font's name table). Not modified.
- `dk2/yazi-pages.json`, `yazi-words.json`, `yazi-ayahs.json`: 604 pages x 15 lines of Unicode text in the app's page
  format. Line text from DigitalKhatt/digitalkhatt-js `quran_text_madina.ts` (MIT), paired line-by-line with the
  1421 Madinah layout; every word is mapped to its Quran.com ayah/word position (83,665 words incl. ayah numbers,
  all verified). Built by `scripts/unicode/build-dk2-data.cjs` in the app repo.

SHA-256 of every file: `SHA256SUMS`. Served via jsDelivr (`cdn.jsdelivr.net/gh/nibrascode/mushafuk-assets@unicode-dk2-v1/dk2/`)
with raw.githubusercontent.com as fallback.
