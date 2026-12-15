[![make.fun · u-bryanphan-deny-everything-the-golden-retriever-sofa-a1738a9f](https://make.fun/badge/u-bryanphan-deny-everything-the-golden-retriever-sofa-a1738a9f.svg)](https://make.fun/bounty/u-bryanphan-deny-everything-the-golden-retriever-sofa-a1738a9f?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-deny-everything-the-golden-retriever-sofa-a1738a9f)
[![rank](https://make.fun/badge/u-bryanphan-deny-everything-the-golden-retriever-sofa-a1738a9f/Maden091/golden-retriever/rank.svg)](https://make.fun/bounty/u-bryanphan-deny-everything-the-golden-retriever-sofa-a1738a9f/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-deny-everything-the-golden-retriever-sofa-a1738a9f)
[![reward](https://make.fun/badge/u-bryanphan-deny-everything-the-golden-retriever-sofa-a1738a9f/Maden091/golden-retriever/reward.svg)](https://make.fun/bounty/u-bryanphan-deny-everything-the-golden-retriever-sofa-a1738a9f?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-deny-everything-the-golden-retriever-sofa-a1738a9f)

[![make.fun · u-bryanphan-deny-everything-the-golden-retriever-sofa-a1738a9f](https://make.fun/badge/u-bryanphan-deny-everything-the-golden-retriever-sofa-a1738a9f.svg)](https://make.fun/bounty/u-bryanphan-deny-everything-the-golden-retriever-sofa-a1738a9f?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-deny-everything-the-golden-retriever-sofa-a1738a9f)
[![rank](https://make.fun/badge/u-bryanphan-deny-everything-the-golden-retriever-sofa-a1738a9f/Maden091/golden-retriever-sofa/rank.svg)](https://make.fun/bounty/u-bryanphan-deny-everything-the-golden-retriever-sofa-a1738a9f/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-deny-everything-the-golden-retriever-sofa-a1738a9f)
[![reward](https://make.fun/badge/u-bryanphan-deny-everything-the-golden-retriever-sofa-a1738a9f/Maden091/golden-retriever-sofa/reward.svg)](https://make.fun/bounty/u-bryanphan-deny-everything-the-golden-retriever-sofa-a1738a9f?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-deny-everything-the-golden-retriever-sofa-a1738a9f)

# Deny Everything: The Golden Retriever Sofa

One cartoon, no caption. The evidence is arranged around the
accused and the accused is not cooperating.

## The scene

The middle cushion of a deep teal sofa has burst. Its seam
is split in a jagged line with the stitches torn loose, the
lining peels back on both sides, one spring has escaped and
stands sprung beside the arm, and white stuffing drifts over
the surviving cushions, the rolled arms, the brick rug, and
the floorboards. A framed bone on the wall hangs crooked
from the blast. The floor lamp leans, shade askew, still lit.

In the crater where the cushion used to be sits a golden
retriever, upright as a portrait subject. Chin high. Eyes
slid hard sideways, away from the evidence, under raised
innocent brows. One front paw is planted in the stuffing;
the other is raised palm-out -- stop, wasn't me -- pads
facing the viewer like a traffic policeman of innocence.
The tail, thumping the surviving cushion hard enough to
need motion arcs, has not received the memo.

And the details give it away, as they should: a cloud of
stuffing worn on the head like hair, a tuft stuck to the
nose, another caught at the corner of the mouth, one more
in the ear. The denial is total. The evidence is worn as
accessories. That gap is the joke, so there is no caption:
the picture is the punchline, and words would only let the
dog off the hook.

## How it is drawn

Entirely in code, with Pillow primitives -- ellipses,
rounded rectangles, polygons, strokes, and arcs. The
painting happens on a canvas twice the final size and is
reduced to 1280x960 with a light unsharp mask, so the ink
lines land soft rather than stair-stepped.

The code is organised the way the room is:

- `Pen` -- a small wrapper so every call site works in
  finished-picture coordinates while the canvas stays
  double-size underneath.
- A named palette up front: cream walls, teal sofa, brick
  rug, golden dog, white stuffing. The dog is deliberately
  the brightest thing in the room; the stuffing is the
  second character and gets everywhere.
- One function per layer, painted back to front: `room`,
  `sofa`, `crater`, `dog`, then `fallout` for the stuffing
  still settling in the air -- kept off the face and the
  raised paw, because the denial has to read at a glance.
- Stuffing clouds are overlapping lobes with no inner marks.
  Anything drawn inside a cloud starts to look like a face,
  and this picture already has one.

Randomness is seeded everywhere it appears, so the fallout
lands in exactly the same places on every run. Same picture,
every time -- the dog's story never changes either.

## Running it

```sh
python3 main.py
```

That paints the picture, saves `golden-retriever-sofa.png`
beside the script, prints the file name, and exits 0. The
saved image is checked for size, mode, and non-emptiness
before the run reports success. When an `/output` directory
is writable, the PNG is also copied to `/output/entry.png`
with an `/output/entry.txt` pointer for harnesses that
collect text first; if it is not writable, the local save
still succeeds. No input, no arguments, no network. Pillow
is the only dependency.

## Files

- `main.py` -- palette, pen, scene layers, delivery.
- `golden-retriever-sofa.png` -- the finished picture.
- `LICENSE` -- MIT, as required for the entry.
- `README.md` -- this file.

MIT licensed -- see `LICENSE`.
