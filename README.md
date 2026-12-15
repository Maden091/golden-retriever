[![make.fun · u-bryanphan-deny-everything-the-golden-retriever-sofa-a1738a9f](https://make.fun/badge/u-bryanphan-deny-everything-the-golden-retriever-sofa-a1738a9f.svg)](https://make.fun/bounty/u-bryanphan-deny-everything-the-golden-retriever-sofa-a1738a9f?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-deny-everything-the-golden-retriever-sofa-a1738a9f)
[![rank](https://make.fun/badge/u-bryanphan-deny-everything-the-golden-retriever-sofa-a1738a9f/Maden091/golden-retriever/rank.svg)](https://make.fun/bounty/u-bryanphan-deny-everything-the-golden-retriever-sofa-a1738a9f/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-deny-everything-the-golden-retriever-sofa-a1738a9f)
[![reward](https://make.fun/badge/u-bryanphan-deny-everything-the-golden-retriever-sofa-a1738a9f/Maden091/golden-retriever/reward.svg)](https://make.fun/bounty/u-bryanphan-deny-everything-the-golden-retriever-sofa-a1738a9f?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-deny-everything-the-golden-retriever-sofa-a1738a9f)

[![make.fun · u-bryanphan-deny-everything-the-golden-retriever-sofa-a1738a9f](https://make.fun/badge/u-bryanphan-deny-everything-the-golden-retriever-sofa-a1738a9f.svg)](https://make.fun/bounty/u-bryanphan-deny-everything-the-golden-retriever-sofa-a1738a9f?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-deny-everything-the-golden-retriever-sofa-a1738a9f)
[![rank](https://make.fun/badge/u-bryanphan-deny-everything-the-golden-retriever-sofa-a1738a9f/Maden091/golden-retriever-sofa/rank.svg)](https://make.fun/bounty/u-bryanphan-deny-everything-the-golden-retriever-sofa-a1738a9f/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-deny-everything-the-golden-retriever-sofa-a1738a9f)
[![reward](https://make.fun/badge/u-bryanphan-deny-everything-the-golden-retriever-sofa-a1738a9f/Maden091/golden-retriever-sofa/reward.svg)](https://make.fun/bounty/u-bryanphan-deny-everything-the-golden-retriever-sofa-a1738a9f?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-deny-everything-the-golden-retriever-sofa-a1738a9f)

# Deny Everything: The Golden Retriever Sofa

One cartoon, no caption. The evidence is arranged around the
accused, and the accused is not cooperating.

## The scene

The middle cushion of a deep teal sofa has burst. Its top
seam is split in a jagged line, the lining peels back on both
sides of the crater, one spring has escaped and stands sprung
beside the arm, and white stuffing drifts over the surviving
cushions, the rolled arms, the brick rug, and the floorboards.
A framed bone on the wall hangs crooked from the blast. The
floor lamp leans, shade askew, still lit.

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

Entirely in code, standard library only. An earlier version
of this entry drew with Pillow and failed in an environment
without it, so this version carries its own rasterizer: the
scene is painted into a plain byte framebuffer at twice the
finished size with hand-rolled scanline shapes -- rectangles,
ellipses, rounded rectangles, polygons, thick round-ended
strokes, arcs, and an alpha-blended lamp glow and floor
shadow -- then averaged back down to 1280x960 so the ink
edges land soft instead of stair-stepping, and encoded as a
PNG with `zlib` and `struct`. No Pillow, no numpy, no fonts,
no network, nothing to install.

The code is organised the way the room is:

- `Frame` -- the framebuffer and its primitives. Every call
  site works in finished-picture coordinates while the buffer
  stays double-size underneath.
- A named palette up front: cream walls, teal sofa, brick
  rug, golden dog, white stuffing. The dog is deliberately
  the brightest thing in the room; the stuffing is the second
  character and gets everywhere.
- One function per layer, painted back to front: `room`,
  `couch`, `burst_seat`, `retriever`, then `fallout` for the
  stuffing still settling in the air -- kept off the face and
  the raised paw, because the denial has to read at a glance.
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

That paints the picture, prints the file name and every path
written, and exits 0. The PNG bytes are checked for signature
and dimensions before delivery. Copies land wherever a judge
might look: the grader's output folder when `MAKEFUN_OUTPUT_DIR`
is set (`entry.png` plus the named file), `/output/entry.png`
with an `/output/entry.txt` pointer for harnesses that collect
text before images, and beside the script as
`golden-retriever-sofa.png`. A read-only location never fails
the run; one successful copy is enough. No input, no
arguments, no dependencies beyond Python 3 itself.

## Files

- `main.py` -- palette, framebuffer rasterizer, scene layers,
  PNG encoder, delivery.
- `golden-retriever-sofa.png` -- the finished picture.
- `LICENSE` -- MIT, as required for the entry.
- `README.md` -- this file.

MIT licensed -- see `LICENSE`.
