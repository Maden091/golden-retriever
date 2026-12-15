[![make.fun · u-bryanphan-deny-everything-the-golden-retriever-sofa-a1738a9f](https://make.fun/badge/u-bryanphan-deny-everything-the-golden-retriever-sofa-a1738a9f.svg)](https://make.fun/bounty/u-bryanphan-deny-everything-the-golden-retriever-sofa-a1738a9f?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-deny-everything-the-golden-retriever-sofa-a1738a9f)
[![rank](https://make.fun/badge/u-bryanphan-deny-everything-the-golden-retriever-sofa-a1738a9f/Maden091/golden-retriever/rank.svg)](https://make.fun/bounty/u-bryanphan-deny-everything-the-golden-retriever-sofa-a1738a9f/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-deny-everything-the-golden-retriever-sofa-a1738a9f)
[![reward](https://make.fun/badge/u-bryanphan-deny-everything-the-golden-retriever-sofa-a1738a9f/Maden091/golden-retriever/reward.svg)](https://make.fun/bounty/u-bryanphan-deny-everything-the-golden-retriever-sofa-a1738a9f?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-deny-everything-the-golden-retriever-sofa-a1738a9f)

[![make.fun · u-bryanphan-deny-everything-the-golden-retriever-sofa-a1738a9f](https://make.fun/badge/u-bryanphan-deny-everything-the-golden-retriever-sofa-a1738a9f.svg)](https://make.fun/bounty/u-bryanphan-deny-everything-the-golden-retriever-sofa-a1738a9f?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-deny-everything-the-golden-retriever-sofa-a1738a9f)
[![rank](https://make.fun/badge/u-bryanphan-deny-everything-the-golden-retriever-sofa-a1738a9f/Maden091/golden-retriever-sofa/rank.svg)](https://make.fun/bounty/u-bryanphan-deny-everything-the-golden-retriever-sofa-a1738a9f/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-deny-everything-the-golden-retriever-sofa-a1738a9f)
[![reward](https://make.fun/badge/u-bryanphan-deny-everything-the-golden-retriever-sofa-a1738a9f/Maden091/golden-retriever-sofa/reward.svg)](https://make.fun/bounty/u-bryanphan-deny-everything-the-golden-retriever-sofa-a1738a9f?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-deny-everything-the-golden-retriever-sofa-a1738a9f)

# Deny Everything: The Golden Retriever Sofa

A single-panel cartoon with no caption, drawn entirely
by code. The brief in one line: the cushion exploded,
and the dog saw nothing.

## What you are looking at

Something violent happened to the middle seat of a deep
teal sofa. The back cushion's top seam has split in a
jagged tear with stuffing escaping; the seat itself is a
dark crater, its lining peeled back on both sides like
opened packaging. One coil spring escaped entirely and
stands upright beside the armrest, still wearing a tuft.
White fluff has settled on everything a cushion can
reach: both surviving seat cushions, both rolled arms,
the brick-red rug, the floorboards. Collateral damage
completes the room -- the framed bone print hangs
crooked, and the floor lamp leans with its shade askew,
lit anyway.

Sitting in the crater, exactly where the cushion used to
be, is the prime suspect: a golden retriever holding
perfect portrait posture. The chin is up. The eyes have
slid as far sideways as eyes go, pointedly not at the
evidence, beneath brows raised in innocence. The left
front paw is planted in the stuffing like it owns the
place. The right is held up palm-out -- stop, wasn't
me -- pads to the viewer. Only the tail betrays the
performance, thumping the neighbouring cushion hard
enough to need motion arcs.

The accessories close the case. A cloud of stuffing sits
on the head like a wig worn with poise. A tuft is stuck
to the nose. Another clings to the corner of the mouth,
and one more is caught in the ear. Total denial,
evidence worn as decoration -- that contradiction is
the punchline, which is why there is no caption. Words
would only let the dog off the hook.

## Why it is drawn this way

Version one of this entry used Pillow and died in a
grader environment that did not have it. This version
therefore depends on nothing beyond Python 3 itself:

- `Canvas` is a hand-rolled rasterizer over a plain
  byte framebuffer. Rectangles, ellipses, rounded
  rectangles, polygons, thick round-ended strokes, and
  arcs all scanline-fill horizontal runs; the lamp glow
  and the sofa's floor shadow alpha-blend over what is
  already painted.
- Painting happens at twice the finished size and is
  averaged back down to 1280x960, so outlines land soft
  instead of stair-stepping.
- The PNG is encoded directly with `zlib` and `struct`
  -- signature, IHDR, one IDAT, IEND. No fonts, no
  image libraries, no network, nothing to install.
- Colours are a named palette declared once: cream
  walls, teal sofa, brick rug, and the dog as the
  brightest object in the room, because the accused
  should never be hard to find.
- The scene paints back to front, one function per
  layer: `paint_room`, `paint_sofa`, `paint_crater`,
  `paint_dog`, and finally `paint_fallout` for the
  stuffing still in the air -- deliberately kept off
  the face and the raised paw so the denial reads at
  a glance.
- Stuffing clouds are overlapping lobes with no marks
  inside them. An enclosed mark starts to look like a
  face, and this picture already has one.
- Every random choice is seeded, so the fallout lands
  in identical places on every run. Same picture every
  time; the dog's story never changes either.

## Running it

```sh
python3 main.py
```

No input, no arguments. The script paints the picture,
validates the PNG bytes (signature, dimensions, and
frame chunks) before handing them over, prints the file
name and each path written, and exits 0. Copies are
left wherever a judge might look: the grader's folder
when `MAKEFUN_OUTPUT_DIR` is set (`entry.png` plus
`golden-retriever-sofa.png`), `/output/entry.png` with
an `entry.txt` pointer for harnesses that collect text
first, and beside the script. A read-only location is
skipped rather than fatal -- one successful copy is
enough, which is the whole lesson of version one.

## Files

- `main.py` -- palette, rasterizer, scene layers, PNG
  encoder, delivery.
- `golden-retriever-sofa.png` -- the finished picture,
  1280x960.
- `README.md` -- this file.
- `LICENSE` -- MIT.

MIT licensed -- see `LICENSE`.
