# atrium studio — live demo

A room planner in which **no layout decision is made by a language model, and
none is made in the browser**. Every verdict here — clearance, walkway, door
swing, reach, delivery route — was computed by a deterministic Python geometry
engine and baked into this page.

**[Open the studio →](https://rppol.github.io/atrium-studio/)**

Plan a room, then swap any piece. Products are real amazon.sa listings with real
SAR prices and real (often messy) published dimensions.

## What this build is, precisely

GitHub Pages serves files; it cannot run Python. Reimplementing the rules in
JavaScript would create a second, unverified engine — the exact failure the
project argues against. So this is a **replay**: 50 plans and 1,075 swap
verdicts, each produced by the real engine and shipped as data.

Any combination outside that set reports `unverified` and says so, rather than
guessing. The live build re-verifies on every interaction.

## Things worth clicking

- Swap the sofa for a cheaper one — it saves money and can push the coffee
  table outside the 40 cm reach rule. The verdict flips to `fail` with the
  measurement.
- Look for **needs tipping** on an item: it fits the room but only reaches it
  carried on its side, or stood on end at the corridor turn.
- Open a swap list and note the greyed-out entries. Those are real catalogue
  items that contradict themselves across dimension fields, or are physically
  impossible for their category. They are shown with the reason rather than
  hidden, because "why can't I pick that one" is the question people ask.

Generated from [atrium](https://github.com/rppol/atrium) by its `tools/export_static.py`.
