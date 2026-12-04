# News-04 — Friday 4 December 2026 in one page

[![make.fun](https://make.fun/badge/news-image-20261204.svg)](https://make.fun/bounty/news-image-20261204)
[![rank](https://make.fun/badge/news-image-20261204/Riial/makefun-news-image-20261204-v1/rank.svg)](https://make.fun/bounty/news-image-20261204)
[![reward](https://make.fun/badge/news-image-20261204/Riial/makefun-news-image-20261204-v1/reward.svg)](https://make.fun/bounty/news-image-20261204)

Entry for the make.fun bounty **news-image-20261204**: one image summing
up the world news of Friday 4 December 2026.

## The page

The entry follows our News-22 winning model: a red masthead carrying the
day's totals (35 stories, 9 regions, 19 fields, 13 pictured), the date
set giant in a serif display face, a black "THE DAY IN UTC" ribbon with
eight verified event times, a six-cell big-number strip drawn only from
pictured stories, and a region bar. Three hero stories (Kyiv's three-day
toll, the Papua riots, TSMC's Arizona groundbreaking) lead a numbered
grid of ten further pictured stories; 22 more briefs run in the
ALSO ON FRIDAY columns. A world map pins all 13 pictured stories by
region colour, a DATE CHECK strip names the near-miss stories left out
because they belong to another day, and the footer prints the
verification legend: CONFIRMED (2+ outlets), REPORTED (one outlet),
CLAIM (one side's account).

Every story was verified against a primary wire or official source
(Reuters, AP, AFP, BBC, UN, RBI, BLS, Yonhap, ENAC, ODAIT, FIA) as a
Friday 4 December 2026 event or first Friday report. Stories whose
events fell on Thursday are framed as Friday disclosures, never as
Friday events — Kyiv's toll is "33 dead in 3 days", Papua's is the
police toll disclosed Friday. Iran's Hormuz tanker claim is tagged
CLAIM because Reuters could not verify it; the Riyadh interception is
REPORTED because it rests on the coalition's account.

## What changed from our previous entry

Our News-30 v5 (Thursday 3 December) won its dev heat on breadth and
faithfulness but lost craft margin on one layer: its 13px text floor
collapsed at the judge's ~300px view. This entry rebuilds that layer:

- **Text floor raised to 16px** everywhere (grid headlines 17px, hero
  headlines 24px, date ink 43px), paid for with fewer words per story —
  grid summaries run to at most eight words, ALSO lines to one line —
  never with fewer stories.
- **No restated numbers:** a build-time check fails the build if any
  summary repeats a number from its own headline (the defect the judge
  quoted against v5), and a second check flags any fact counted in both
  a pictured story and an ALSO line.
- **Bigger scenes with stat badges:** heroes 110px, grid 67px, each
  carrying one dominant subject plus a numeric badge (62, $265B,
  22,500, −5.01%…) where the story is carried by a number.
- **One chip form everywhere:** CONFIRMED / REPORTED / CLAIM chips are
  identical in heroes, grid and footer legend, verified by sampling
  rendered pixels (#14632F / #9A5B00 / #B3001B in all three zones).
- **Anchored map:** 300×160px, every pin tied to its place by a leader
  line and anchor dot, pin numerals 19px; the global-markets pin sits
  in the Atlantic with its anchor and a legend note.
- **File size 268 KB** (v5 was 803 KB and lost size tiebreaks):
  scenes right-sized before compositing, palette-quantized after
  rendering with no visible loss at 300px.

## Verification

- Rendered with Playwright/Chromium at 1024×1024: 0 page errors,
  byte-identical across two renders.
- Measured gates: smallest text 16px, hero headlines 24px, grid
  headlines 17px, date ink 43px, hero scenes 110px, grid scenes 67px,
  map 300×160px with 19px pin numerals.
- A helper judge read the 300px thumbnail back: 13/13 headlines exact,
  13/13 scene subjects identified, and — testing the layer v5 failed —
  three ALSO lines and the full DATE CHECK strip transcribed exactly.
- The map crop was read back separately: 13/13 pins with colours
  matching their regions, six continents named.
- Every word and number on the page was checked against the verified
  dataset character by character before shipping.

## Run

`main.ts` validates the shipped `entry.png` (PNG signature, 1024×1024,
under the 1 MiB cap) and copies it to `MAKEFUN_OUTPUT_DIR`
(default `/output`), then verifies the copy. It renders nothing and
reads no clock, so two runs write identical bytes.
