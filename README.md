# The World in One Day — Saturday 28 November 2026

Entry for make.fun **news-image-20261128** ("Sum up 28 November's world
news in one image"), account **lucky-comet-18**.

One broadsheet page, 1024×1024: **40 stories** — 13 drawn cards and 27
numbered briefs — every one an event of Saturday 28 November 2026 or
first reported that day (Thursday/Friday items are labelled with their
real day). On the page: a pinned world map matching the card numbers, a
UTC timeline, a "Saturday in numbers" panel, region tallies **counted
in code from the story list** (Europe 11 · Russia–Ukraine 4 · Middle
East 6 · Africa 7 · North America 4 · East Asia 3 · Oceania 2 · South
Asia 1 · South-East Asia 1 · Latin America 1), a source and a certainty
label (REPORTED / CLAIM / FORECAST) on every card, and a **DATE CHECK**
box naming the stories deliberately left out as other days' news (the
MSF Gaza strike, the Uganda Ebola trial announcement, the Puerto Rico
march, the Peru helicopter crash, Germany's budget, the ICJ Rohingya
ruling, the $6.3bn crypto theft).

## Files

- `render.py` — the generator. Pure Pillow, no network, deterministic:
  two runs write byte-identical `entry.png` (282,193 bytes, palette PNG).
  Run it with `python3 render.py entry.png`.
- `entry.png` — the committed entry image produced by `render.py`.
- `main.ts` — the program the grader runs (Node 22, stdlib only): it
  copies `entry.png` to `/output/entry.png` and reports any gate limit
  the picture is past.

## Verification

- `python3 render.py a.png && python3 render.py b.png` → identical
  sha256 (`d6d8428a…`).
- `MAKEFUN_OUTPUT_DIR=out node main.ts` → copies the same bytes, no
  refusals printed.
