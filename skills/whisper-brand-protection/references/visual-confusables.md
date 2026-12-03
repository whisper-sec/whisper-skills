# Visual confusables for brand domains

An excerpt of the Whisper visual-confusables dataset, for ordering look-alike domains by how they render
in the fonts browsers paint into the address bar. For each character a brand domain can use, it lists the
Unicode characters that render the same, and in which browsers.

- **Source**: https://github.com/whisper-sec/visual-confusables, version 1.0 (2026-06-14). Explorer:
  https://lookalikes.whisper.security
- **Licence**: Creative Commons Attribution 4.0 International,
  https://creativecommons.org/licenses/by/4.0/. Credit: Whisper Security, lookalikes.whisper.security.
  The candidate pairs derive from the Unicode Character Database, under the Unicode License:
  https://www.unicode.org/license.txt. This file keeps that licence; the rest of the repository is MIT.
- **Changes from the source**: only pairs in which one character is allowed in a domain label written
  in a to z, 0 to 9 and hyphen, and the other is a single character that international domain names
  keep unchanged, so it can appear in a registered domain. Sorted by the domain character and rewritten
  as a table, with the per-font verdicts kept and the similarity scores dropped.

## Reading the table

Each browser column is one font stack: Chrome and Android paint Roboto with Noto, Safari and Chrome on
macOS and iOS paint San Francisco, and Edge and Chrome on Windows paint Segoe UI.

- **strict**: the two characters render near-identical in that font.
- **at a glance**: they fool a quick read at address-bar size.
- **—**: they render visibly different in that font, so a substitution of them does not fool that
  browser's users.

A character the table does not list against a brand character is not confusable with it in any of the
three fonts, as measured. The dataset compares single characters: it says nothing about a swapped,
doubled, missing or added letter, about a sequence such as `rn` for `m`, or about a different top-level
domain.

| In the brand | Look-alike | Code point | Name | Chrome, Android | Safari | Edge |
|---|---|---|---|---|---|---|
| `-` | `˗` | U+02D7 | Modifier Letter Minus Sign | — | — | at a glance |
| `-` | `‐` | U+2010 | Hyphen | strict | strict | strict |
| `6` | `б` | U+0431 | Cyrillic Small Letter Be | at a glance | — | — |
| `8` | `𐌚` | U+1031A | Old Italic Letter Ef | — | at a glance | at a glance |
| `a` | `а` | U+0430 | Cyrillic Small Letter A | strict | strict | strict |
| `b` | `ᑲ` | U+1472 | Canadian Syllabics Ka | — | at a glance | — |
| `c` | `с` | U+0441 | Cyrillic Small Letter Es | strict | strict | strict |
| `c` | `𐐽` | U+1043D | Deseret Small Letter Chee | — | — | at a glance |
| `c` | `ᴄ` | U+1D04 | Latin Letter Small Capital C | at a glance | strict | strict |
| `c` | `ⲥ` | U+2CA5 | Coptic Small Letter Sima | — | — | strict |
| `c` | `ꮯ` | U+ABAF | Cherokee Small Letter Tli | — | — | strict |
| `d` | `ԁ` | U+0501 | Cyrillic Small Letter Komi De | strict | — | strict |
| `d` | `ᑯ` | U+146F | Canadian Syllabics Ko | — | at a glance | — |
| `e` | `е` | U+0435 | Cyrillic Small Letter Ie | strict | strict | strict |
| `f` | `ẝ` | U+1E9D | Latin Small Letter Long S With High Stroke | at a glance | — | at a glance |
| `f` | `ꞙ` | U+A799 | Latin Small Letter F With Stroke | at a glance | — | at a glance |
| `f` | `ꬵ` | U+AB35 | Latin Small Letter Lenis F | strict | — | strict |
| `g` | `ɡ` | U+0261 | Latin Small Letter Script G | strict | strict | strict |
| `g` | `ց` | U+0581 | Armenian Small Letter Co | — | — | strict |
| `h` | `һ` | U+04BB | Cyrillic Small Letter Shha | strict | strict | strict |
| `h` | `հ` | U+0570 | Armenian Small Letter Ho | — | — | strict |
| `i` | `ı` | U+0131 | Latin Small Letter Dotless I | — | at a glance | at a glance |
| `i` | `і` | U+0456 | Cyrillic Small Letter Byelorussian-Ukrainian I | strict | at a glance | strict |
| `i` | `ӏ` | U+04CF | Cyrillic Small Letter Palochka | — | at a glance | at a glance |
| `j` | `ϳ` | U+03F3 | Greek Letter Yot | strict | at a glance | strict |
| `j` | `ј` | U+0458 | Cyrillic Small Letter Je | strict | at a glance | strict |
| `l` | `|` | U+007C | Vertical Line | at a glance | — | at a glance |
| `l` | `ǀ` | U+01C0 | Latin Letter Dental Click | at a glance | — | at a glance |
| `l` | `ߊ` | U+07CA | Nko Letter A | — | at a glance | — |
| `l` | `𐊊` | U+1028A | Lycian Letter J | — | — | at a glance |
| `l` | `𐌉` | U+10309 | Old Italic Letter I | — | — | at a glance |
| `l` | `𐌠` | U+10320 | Old Italic Numeral One | — | — | at a glance |
| `l` | `ᛁ` | U+16C1 | Runic Letter Isaz Is Iss I | at a glance | — | at a glance |
| `l` | `𖼨` | U+16F28 | Miao Letter Gha | — | — | at a glance |
| `l` | `𞣇` | U+1E8C7 | Mende Kikakui Digit One | — | at a glance | at a glance |
| `l` | `⏽` | U+23FD | Power On Symbol | — | at a glance | — |
| `l` | `ⵏ` | U+2D4F | Tifinagh Letter Yan | at a glance | at a glance | at a glance |
| `l` | `ꓲ` | U+A4F2 | Lisu Letter I | at a glance | at a glance | at a glance |
| `n` | `ո` | U+0578 | Armenian Small Letter Vo | — | at a glance | strict |
| `o` | `ο` | U+03BF | Greek Small Letter Omicron | strict | strict | strict |
| `o` | `о` | U+043E | Cyrillic Small Letter O | strict | strict | strict |
| `o` | `օ` | U+0585 | Armenian Small Letter Oh | — | at a glance | strict |
| `o` | `𐐬` | U+1042C | Deseret Small Letter Long O | — | — | at a glance |
| `o` | `𐓪` | U+104EA | Osage Small Letter O | — | at a glance | strict |
| `o` | `ჿ` | U+10FF | Georgian Letter Labial Sign | — | — | strict |
| `o` | `ᴏ` | U+1D0F | Latin Letter Small Capital O | strict | strict | strict |
| `o` | `ⲟ` | U+2C9F | Coptic Small Letter O | — | at a glance | strict |
| `p` | `ρ` | U+03C1 | Greek Small Letter Rho | strict | at a glance | at a glance |
| `p` | `р` | U+0440 | Cyrillic Small Letter Er | strict | at a glance | strict |
| `p` | `⍴` | U+2374 | Apl Functional Symbol Rho | at a glance | — | at a glance |
| `p` | `ⲣ` | U+2CA3 | Coptic Small Letter Ro | — | — | strict |
| `q` | `ԛ` | U+051B | Cyrillic Small Letter Qa | strict | — | strict |
| `q` | `գ` | U+0563 | Armenian Small Letter Gim | — | — | strict |
| `q` | `զ` | U+0566 | Armenian Small Letter Za | — | — | strict |
| `r` | `г` | U+0433 | Cyrillic Small Letter Ghe | — | — | at a glance |
| `r` | `ᴦ` | U+1D26 | Greek Letter Small Capital Gamma | — | at a glance | at a glance |
| `r` | `ⲅ` | U+2C85 | Coptic Small Letter Gamma | — | at a glance | at a glance |
| `r` | `ꭇ` | U+AB47 | Latin Small Letter R Without Handle | at a glance | — | at a glance |
| `r` | `ꮁ` | U+AB81 | Cherokee Small Letter Hu | — | — | at a glance |
| `s` | `ѕ` | U+0455 | Cyrillic Small Letter Dze | strict | strict | strict |
| `s` | `𐑈` | U+10448 | Deseret Small Letter Zhee | — | — | at a glance |
| `s` | `ꜱ` | U+A731 | Latin Letter Small Capital S | strict | at a glance | at a glance |
| `s` | `ꮪ` | U+ABAA | Cherokee Small Letter Du | — | at a glance | strict |
| `u` | `υ` | U+03C5 | Greek Small Letter Upsilon | — | at a glance | — |
| `u` | `ս` | U+057D | Armenian Small Letter Seh | — | at a glance | strict |
| `u` | `ᴜ` | U+1D1C | Latin Letter Small Capital U | — | at a glance | — |
| `u` | `ꭎ` | U+AB4E | Latin Small Letter U With Short Right Leg | at a glance | — | at a glance |
| `v` | `ν` | U+03BD | Greek Small Letter Nu | strict | — | — |
| `v` | `ѵ` | U+0475 | Cyrillic Small Letter Izhitsa | at a glance | — | — |
| `v` | `ᴠ` | U+1D20 | Latin Letter Small Capital V | strict | strict | strict |
| `v` | `ꮩ` | U+ABA9 | Cherokee Small Letter Do | — | at a glance | strict |
| `w` | `ԝ` | U+051D | Cyrillic Small Letter We | strict | at a glance | strict |
| `w` | `ᴡ` | U+1D21 | Latin Letter Small Capital W | strict | — | strict |
| `w` | `ꮃ` | U+AB83 | Cherokee Small Letter La | — | at a glance | strict |
| `x` | `х` | U+0445 | Cyrillic Small Letter Ha | strict | strict | strict |
| `y` | `у` | U+0443 | Cyrillic Small Letter U | strict | at a glance | strict |
| `y` | `ү` | U+04AF | Cyrillic Small Letter Straight U | — | at a glance | at a glance |
| `y` | `ỿ` | U+1EFF | Latin Small Letter Y With Loop | — | — | at a glance |
| `y` | `ꭚ` | U+AB5A | Latin Small Letter Y With Short Right Leg | at a glance | — | — |
| `z` | `ᴢ` | U+1D22 | Latin Letter Small Capital Z | strict | strict | strict |
| `z` | `ꮓ` | U+AB93 | Cherokee Small Letter No | — | — | strict |
