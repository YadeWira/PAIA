# PAIA codec

Stream version 8 (written since 0.1.0, and
read forever: [STABILITY.md](STABILITY.md)).

## GIF

A GIF's images are LZW streams. PAIA decodes each one to its palette
indices, codes the indices with a context-mixing model, and rebuilds the LZW
from them on extraction, **bit for bit**.

### Rebuilding the LZW exactly (`pas/paiagif.pas`)

Given the pixels, an LZW encoder has little freedom: almost every GIF
encoder emits, at each step, the longest string already in its dictionary.
So the codes follow from the pixels, and what has to be stored is only what
an encoder chooses:

| choice | stored as |
|---|---|
| a clear code at the start | a flag |
| when it clears the dictionary | the dictionary's next code at which it does (`clearAt`), chosen among those seen in the stream as the one that leaves the fewest exceptions |
| any code the rules above and greedy matching do not predict | an exception: its position and the code |
| the end code | a flag |
| the unused bits of the last byte, and bytes after the end | as they are |
| the sub-block lengths | one size (all blocks but the last), or the list |

So any LZW stream comes back, whatever the encoder: an unusual one only
costs more exceptions. `Analyse` rebuilds every stream and compares it with
the original before taking the image; one that does not come back stays as
bytes.

Images are found by their content, not by the file's name: every GIF
stream in the file (after a MacBinary header, two GIFs one after the
other...), and only images whose sub-blocks are complete.

### The models (`pas/paiamodel.pas`)

- **The canvas.** Each GIF stream's images are composed as a viewer
  composes them: each at its offset, transparent pixels leaving the
  canvas as it was, and the previous image's disposal applied before the
  next one (2: cleared, 3: put back as it was). Interlaced images are put
  in place row by row. So each pixel has, under it, what the canvas
  showed before this image, and what the previous image had at the same
  place (or that it was transparent there): animations whose frames are
  small rectangles at an offset, as most optimized GIFs are, get their
  previous frame as context too.
- **Pixels**: first a flag, "it is the candidate": the canvas under it,
  or this image's transparent index if the image has used it more than
  the canvas's value so far (or else the left pixel, or the one above), from six contexts
  of which pixels around equal the candidate, the run of hits so far, and
  the values around; most pixels of a GIF end there, with one binary
  decision. When it is not the candidate: its bits from the top, with the
  neighbours as they are seen (a transparent one replaced by the canvas
  under it), 36 contexts: nine of the nearest (order 0; left;
  up; left and up; left, up, up-left, up-right; left, left-left, up,
  up-up; the previous frame's pixel with left and up; the previous frame's
  pixel, right and below; up-left, up, up-right), 19 of neighbours up to
  four pixels away and of the column (pairs and triples, as paq8px's 8-bit
  image model has them), two of a match (what followed the last six
  pixels where they were last seen, and for how long they have agreed),
  and two of the pixels one period back across and down, when the image
  repeats itself (a tiled background: the encoder looks for the distance
  from 8 to 512 at which most pixels repeat, and sends it). Three logistic
  mixers, chosen by the bit's position and whether left = up, the previous
  frame's pixel = left, up = up-right; by the bits so far; and by the left
  pixel; a fourth mixes the three, chosen by the bit's position and the
  match's length; then two adaptive probability maps (on left and on up).
  "The previous frame's pixel" is the canvas under it. The match also
  gives the flag a seventh context.
- **Everything else** (headers, palettes, extensions, the side
  information): orders 0 to 3 and a match model, mixed.

The counters of a context sit in slots of 16 (a 64-byte cache line), one
for the high bits of a pixel and one for the low four (as lpaq does); the
tables are sized from the input (2^12 to 2^22 counters each; the 27
contexts past the nearest nine a quarter of that: 244 MB at most instead
of 544, for 0.2% more), and a zeroed table is the initial state, so
nothing has to be filled.

Integer arithmetic only: the same bytes on every platform.

### Pascal and C

The pixel model's loop is in C as well (`pas/paiapix.c`), operation for
operation the same as `TPixelModel.CodeImagePascal`: the release build uses
the C, the checked build (range and overflow checks) the Pascal, and the
tests demand the same `.paia` from both. `-dPAIA_PURE` makes a release
build without C. C came in after measuring: with callgrind, the pixel
model was 94% of the instructions, the LZW analysis 4%.

### Measurements

The 62 `.gif` files of the sample corpus (25.96 MB; some are not GIF:
MacBinary, Maya, Paint Shop Pro, text), each compressed, extracted and
compared, all 62 coming back the same:

| | total | |
|---|---|---|
| PAIA 0.0.1, first version | 12,155,500 | 46.82% |
| PAIA 0.0.2 (the candidate flag) | 11,855,109 | 45.67% |
| PAIA 0.0.3 (the canvas) | 11,636,648 | 44.82% |
| PAIA 0.0.4 (a match model for the plain bytes) | 11,628,335 | 44.79% |
| PAIA 0.0.10 (learning rates) | 10,921,800 | **42.07%** |

The canvas matters most for optimized animations (frames as small
rectangles at an offset, with transparency): earthmorph3.gif 58.1% ->
44.1%, aol.gif 51.5% -> 39.7%, and on 8 GIFs made with ffmpeg and
ImageMagick's `-layers Optimize` from videos of the sample corpus (13.1
MB): 57.45% -> 54.79% (xz -9e: 98.15%).
| xz -9e | 24,817,388 | 95.60% |
| 7z -mx9 (LZMA2) | 24,817,882 | 95.60% |

Every image found in the corpus came back exactly; on the largest files,
59 exceptions in 5.9 MB (`example.gif`) and none in most.

**Speed** is per pixel, not per byte: a GIF holds its pixels compressed
10 to 50 times, so a 0.8 MB file can be 11 million pixels. On 10 files of
the corpus (1.86 MB, 20.9 million pixels; best of 2, one core, other work
on the machine), compressing (which also decodes, to verify) and
extracting:

| version | compress | extract | size |
|---|---|---|---|
| 0.0.1, Pascal | 61.3 s | 30.8 s | 41.19% |
| counters in one word, in cache-line slots, sized tables | 53.3 s | 24.7 s | 41.19% |
| the candidate flag | 31.3 s | 13.8 s | 40.06% |
| the pixel model in C | 22.4 s | 9.1 s | 40.06% |
| contexts hashed only when the flag misses; gcc -O3 | 19.4 s | 7.9 s | 40.06% |
| fewer passes choosing the clear rule | 18.7 s | 7.7 s | 40.06% |
| the canvas | **20.1 s** | **8.1 s** | **35.64%** |

That is 2.6 million pixels a second extracting, 1.0 compressing; 3x and
3.8x faster than the first version. The Pascal-only build: 29.7 s and 12.6 s.

### Learning rates (0.0.10)

The mixers had kept the rates they were given first. Swept on the 10
files of the speed set, one setting at a time: the pixel bits' and the
flag's mixers learning at 1/2^11 instead of 4/2^10 (-5.5%), counters that
stop slowing down sooner (their rate floors at 1/32 instead of 1/257) and
faster adaptive probability maps (-1%). 661,669 -> 619,078 bytes (-6.4%).
On files the sweep did not see: the GIF corpus 44.79% -> 42.07%, the
optimized GIFs 54.78% -> 52.13%. The C model takes the mixer's shift
from the Pascal side too, and gives the same bytes.

### 36 contexts (stream version 9)

Against paq8px -8 file by file on the benchmark's GIF set (39 files, 36.9
MB), PAIA lost by 5 to 12% on photographs and their animations
(`example.gif`, one 4608x3072 image: 37.65% against 33.48%) and by 40% on
a tiled background (`wtrback.gif`), wherever paq8px reads the GIF. What
each step did, on 14 of those files (2.62 MB of output):

| | output | |
|---|---|---|
| version 9 before | 2,618,100 | |
| 40 more contexts of neighbours and the column | 2,530,248 | -3.4% |
| a match on the last six pixels | 2,504,903 | -1.0% |
| the mixer learning at 1/2^13 instead of 1/2^11 | 2,435,738 | -2.8% |
| two more mixers and one mixing them | 2,395,231 | -1.7% |
| only the 25 of the 40 worth more than 500 bytes each; their tables a quarter | 2,410,221 | +0.6% |
| the second probability map weighed more | 2,408,021 | -0.1% |
| the period across and down | **2,387,798** | -0.8% |

Tried and left out: the palette sorted by brightness, so that the top
bits of an index say how bright it is (+0.03%), and contexts of the
colours themselves (the gradient's prediction, the palette entry nearest
it, the average of left and up: -0.2%, nothing once the mixers were
there). A faster mixer for the flag was worse.

The whole set: **44.74% -> 41.59%** (16,522,061 -> 15,358,518 bytes;
paq8px -8: 48.68%, though it reads only some of these GIFs). Better on 35
of the 39 files: 21% on `wtrback.gif` and `SAMPLES.GIF`, 7% on
`example.gif`. It costs speed: these 14 files take 78 s of processor time
instead of 20.

The same sweep, model by model, on files of their own formats (0.0.11):

| model | what it codes | change | set | gain |
|---|---|---|---|---|
| FLIC pixels and tokens | FLI/FLC chunks | both mixers at 1/2^11, a faster APM | 6 FLICs, 2.6 MB | -3.7% |
| bitmap bytes (`TDibModel`) | ANI bitmaps, IFF ANIM planes, VP8L literals | mixer at 1/2^11 | 4 ANIs, 4 ANIMs, 4 WebPs, 10.3 MB | -3.5% |
| VP8L tokens | VP8L structure and symbols | mixer at 1/2^11 | 4 lossless WebPs | -0.7% |
| IFF ANIM tokens | ANIM structure | mixer at 1/2^11 | the 14 ANIMs | -0.7% |
| plain bytes | headers, palettes, other files | mixer at 2/2^10 | 21 files that are not FLICs | -1.8% |

Counters that stop slowing down sooner, or later, did not help any of
them (unlike GIF's).

## FLI and FLC (`pas/paiafli.pas`)

Autodesk Animator's FLICs keep their frames as chunks of simple codes:
BYTE_RUN (a whole frame, run-length coded), DELTA_FLI (byte runs against
the previous frame), DELTA_FLC (the same in 16-bit words), COPY and BLACK;
the 15-, 16- and 24-bit FLCs (magic 0xAF12, and 0xAF44 from Dave's Targa
Animator) the same with pixels of 2 or 3 bytes: DTA_BRUN, DTA_LC and
DTA_COPY. These are not decoded and rebuilt as GIF's LZW is: each
chunk's bytes are coded **in their own order, field by field**, the coder
knowing at every byte what it is:

- a field of the structure (a line's packet count, a skip, a run length,
  a line count, SS2's opcodes) goes to a token model: its kind, and the
  same kind's last value or the room left on the line, as contexts;
- a pixel goes to a pixel model that sees the image as the chunks build
  it: its neighbours there, and what was at its place (and right of it,
  below it) before this chunk changed it;
- both also have a match model: an animation that loops, or repeats a
  stretch, finds it again however far back it is.

So any chunk comes back exactly, whatever its encoder did (a wrong packet
count in a BYTE_RUN line, padding, runs past the edge): there is nothing to
predict about the encoder and nothing to check but the whole file. A
BYTE_RUN line's packet count, which decoders ignore, is coded after the
line's packets, knowing how many there were. A pixel of 2 or 3 bytes is
coded a byte at a time, each with the same byte of its neighbours, and the
pixel's lower byte for the next one.

Also taken: palette changes (COLOR_256, COLOR_64: each value with the one
it replaces as context), the postage stamp (PSTAMP, in the prefix chunk
0xF100 or a frame: a small BYTE_RUN or COPY image of its own), and sound:
some FLIs carry 16-bit samples in a chunk "DS" (0x5344) in each frame,
coded as the difference from 2 s[-1] - s[-2], modulo 65536 so that any
value comes back, the previous difference's size as context, across the
frames. Other chunks stay with the plain bytes.

| 29 FLICs of the sample corpus (18.1 MB) | total | |
|---|---|---|
| PAIA 0.0.4 | 5,860,651 | 32.43% |
| PAIA 0.0.11 (learning rates) | 5,614,008 | **31.07%** |
| xz -9e | 8,394,672 | 46.45% |

With stream 9 (palettes, stamps, sound, 16-bit FLCs), measured on
13/11/2026: the benchmark's FLIC set (28 files, 18.0 MB) 30.99% with
0.2.0 and 30.58% now; all 33 FLICs of the corpus with 8-bit pixels,
32.47% and 30.87%, most of it the sound of LSATBURN.FLC (1,189,507 ->
1,116,548 bytes); the corpus's 16-bit FLC, flyby.flh, 44,355 -> 38,153
bytes (xz: 49,640). Every file came back the same.

| (0.2.0, before) | | |
|---|---|---|

| 29 FLICs of the sample corpus (18.1 MB) | total | |
|---|---|---|
| PAIA 0.0.4 | 5,860,651 | 32.43% |
| PAIA 0.0.11 (learning rates) | 5,614,008 | **31.07%** |
| xz -9e | 8,394,672 | 46.45% |

Each came back the same (and the 22 files named `.fli`/`.flc` there that
are not FLICs: 88.35%, xz 87.23%). The model is Pascal only for now: a
2.8 MB FLIC (306 frames of 160x100) takes 8 s to compress and verify.

## ANI (`pas/paiadib.pas`)

A Windows animated cursor is a RIFF "ACON" whose frames are ICO or CUR
files, and their images are device-independent bitmaps, not compressed
(PNG ones stay as bytes). As for FLICs, each bitmap's rows (the colour
bitmap, then the 1-bit AND mask) are coded byte by byte in their own
order, each byte knowing its channel and its place, so they come back
exactly by construction. The contexts: the same channel's left, up and
diagonal neighbours, a gradient (left + up - up-left), the channel coded
before in the same pixel and how it changed from the left one (B -> G ->
R), the same byte of the previous frame of the same shape, and a match
model.

| 26 ANIs of the sample corpus (12.9 MB) | total | |
|---|---|---|
| PAIA 0.0.5 | 1,160,270 | 8.98% |
| PAIA 0.0.7 (repeated frames as references) | 1,161,523 | 8.98% |
| PAIA 0.0.11 (learning rates) | 1,055,316 | **8.16%** |
| xz -9e | 1,899,296 | 14.69% |

Each came back the same; so did the 40 files named `.ani` there that are
not ANIs (107 MB: 63.82%, xz 65.75%).

### The true-colour model (32-bit cursors, WebP's colours)

`TrueRows` codes each byte of a 24- or 32-bit bitmap with 32 sets of
counters on its neighbours, the frame before, a smaller size of the same
frame, the channels already coded and an adaptive linear predictor, plus,
in stream version 9:

- how busy the place is (the neighbours' differences, log-quantized);
- a blend of six predictions (gradient, average, the linear predictor,
  the gradient along the upper right, the frame before moved as the
  neighbours moved, and WebP's own prediction), each weighted by
  1/(1+e)^2 with e its errors at the four neighbours above and left;
- for seven predictions, at each bit, where the prediction lies from the
  middle of the values the bits so far leave (-64..63), with how sure the
  blend is or how busy the place: counters that learn the same thing at
  every brightness;
- three mixers (by the channel and what is known, by how busy the place
  is, by the blend's value) and one over them.

| | before | stream 9 now |
|---|---|---|
| the 26 ANIs above | 686,605 (5.31%) | 660,145 (5.11%) |
| the 17 WebPs of the bench | 11,434,383 (79.27%) | 11,326,268 (78.52%) |

It is about 2.5 times slower on true-colour images (abydos.webp, alpha
planes: 115 s -> 300 s).

## IFF ANIM (`pas/paiaiff.pas`)

An Amiga ANIM is a FORM ANIM of FORM ILBMs: the first frame as a BODY
(bitplanes, row by row and plane by plane, ByteRun1-compressed or not),
each other as a DLTA. Every delta method FFmpeg reads is taken:

| method | what it holds |
|---|---|
| 5, Byte Vertical Delta (the most used) | per plane a pointer; per column of bytes, operations down the rows: skip rows, repeat a byte, bytes as they are |
| 3, short horizontal delta | per plane, words at offsets along the plane, and runs of words |
| 7, short or long vertical delta | as 5, on columns of words or longwords (ANHD bits, bit 0), the operations and the data in separate lists |
| 8, short or long vertical delta | as 7, the counts and operations as wide as the data, in one list |
| 74, "J" | groups of bytes at offsets into the interleaved bitmap: down a column through the planes, or rectangles of rows |
| 100, 101 | per plane, entries of a run of one value down the rows, or values: longwords (100), words (101) |
| 108 | per plane, (offset, count) pairs and their words apart, down the rows or across |

As for FLICs, a BODY's and a DLTA's bytes are coded in their own order,
field by field: the structure (pointers, operation counts, operations,
repeat counts, offsets, ByteRun1 headers) to a token model, the bitplane
bytes to a model that sees the bitmaps as the frames build them: what the
byte replaces, the frame shown before, the bytes above and to the left in
its plane, the plane below at the same place, and a match model. The
frames are double buffered, as Amiga players draw them: a delta changes
the frame two back (unless its ANHD says one back). The other reading,
one back, compresses worse on every file tried, as it should.

A BODY's mask plane (BMHD masking 1, after the colour planes in each row)
is walked as one more plane, as FFmpeg reads it. Methods 5 and the BODYs
are walked in the order of their bytes. The
others keep their operations and their data apart, or write through
offsets, so they are walked as a player reads them, and each byte is
coded where the walk first needs it (a token, or a bitplane byte at the
place it goes); the bytes no walk reached (padding, unused tables, damage)
are coded after, in order. The decoder walks the same way, so any delta,
broken or not, comes back the same.

| 14 ANIMs of the sample corpus (6.1 MB) | total | |
|---|---|---|
| PAIA 0.0.5 (everything as plain bytes) | 3,336,322 | 54.47% |
| PAIA 0.0.6 | 2,842,474 | 46.41% |
| PAIA 0.0.11 (learning rates) | 2,760,975 | 45.08% |
| PAIA, stream 9 (methods 3 and 74 taken) | 2,647,964 | **43.23%** |
| paq8px v217 -8 | | 43.85% |
| xz -9e | 3,198,248 | 52.22% |

The corpus's file of method 3 went from 149,938 bytes to 79,005 (xz:
129,992), its file of method 74 from 369,289 to 327,195 (xz: 370,192).
`tests/anim` has samples of every method, written by
`tests/tools/mkanim.py` and checked against FFmpeg's reading of them by
`tests/tools/check_anim.py`; 3,300 damaged copies of them went through
the checked build without an internal error, all back the same.

## FLIF (`pas/paiaflif.pas`)

A FLIF is a header (dimensions, frames, metadata chunks) and one
range-coded stream (a 24-bit RAC) of binary decisions, each made with a
12-bit chance from FLIF's own model: MANIAC trees over the properties of
each pixel's neighbourhood, after colour transforms (YCoCg, Color_Buckets,
palettes, Frame_Shape, Frame_Lookback, and five more), interlaced by zoom
levels or in scanlines.

PAIA does not decode the pixels to model them anew. It replays FLIF's
decoder (a port of the reference implementation's, Apache 2.0, see NOTICE)
and codes each decision, with FLIF's chance for it as one of the model's
inputs, next to counters on what the decision is (part of the stream,
kind of bit, plane, zoom level, the pixel's guess, the last decisions),
mixed and refined. On the way back the same decoder runs on the decisions
PAIA's model gives back, and each is written again by a range encoder
written as the exact inverse of FLIF's decoder. The stream comes back byte
for byte whatever it holds; the decoder does not undo the transforms. The
few bytes FLIF's encoder flushes at the end (four, in every file tried)
are kept as they are.

Exactness does not rest on the port: both directions run the same code,
and a FLIF is taken only after its decisions, written again, gave back its
stream. Its compression does: a chance that differed from FLIF's would be
a worse prediction. The port was checked decision by decision against
FLIF 0.4's own decoder (its RAC instrumented to log each chance and bit):
the 2 FLIFs of the sample corpus (39.8 and 48.5 million decisions), 39
files written by FLIF's encoder with every transform, interlaced and not,
8 and 16 bits, grey, RGB and RGBA, palettes, animations with repeated
frames, the three predictors for invisible pixels, `-K` and other chance
parameters; and the 12 samples of `tests/flif`. All equal.

### The model of the decisions

FLIF's chance comes from the MANIAC leaf the pixel's properties lead to,
and it is a chance of one bit of the pixel's value, minus FLIF's guess,
written as a zero flag, a sign, an exponent and the mantissa bits, from
the highest. It knows nothing of the bits above in the mantissa, and the
guess is one of three fixed predictors. PAIA's model sees, for each
decision, besides FLIF's chance (an input of the mixers and a context):

- what the decision is: part, kind of bit, its index, plane, zoom level;
- the leaf (each plane's tree, numbered as the decoder makes them);
- the bits of the value's magnitude decided so far, and the range the
  value can take;
- the properties the tree saw, quantized (sign and two bits of magnitude);
- five other predictions of the pixel: three gradients over the
  neighbours that are known (which ones depends on the zoom level, or
  the scanline), the same pixel in the previous frame (in the first
  frame: Co and Cg follow Y's departure from its own average, or the
  median), and a blend of the first four, each weighted by 1/(1+e)^2
  with e its errors at four neighbours (PJA's blended predictors). For
  each, what it implies of this decision: the bit, or that it no longer
  fits the bits decided.

26 sets of counters on hashes of these, three mixers (selected by the
kind of bit and FLIF's chance, by the decision's index, and by what the
five predictions imply), a mixer of the three, and two APMs (on the
decision and FLIF's chance, on the leaf).

| FLIF | size | PAIA | |
|---|---|---|---|
| abydos.flif (corpus, 16 frames 800x600 RGBA) | 1,642,162 | 1,110,756 | 67.64% |
| 335_b3a_0.flif (corpus, 16 frames 800x600 RGBA) | 2,456,312 | 1,990,996 | 81.06% |
| 320x240 RGBA, 16 bits (written by FLIF 0.4) | 157,737 | 128,357 | 81.37% |
| the 41 FLIFs of the bench (7,459,552 bytes) | | 6,118,624 | 82.02% |

The first model (FLIF's chance and counters on what the decision is)
gave 96.53% on the same 41 files. The price is time: about three times
slower than that one.

## WebP (`pas/paiawebp.pas`): VP8L

Lossless WebP frames (VP8L chunks) and the lossless alpha of lossy ones
(ALPH chunks, compression 1: a VP8L stream without its header) are taken.
A VP8L encoder chooses a great deal (transforms, prefix codes, matches,
cache), and none of it is guessed: the stream is walked field by field as
a decoder reads it (the header, the transforms and their sub-images, the
colour cache, the meta prefix codes, each prefix code as its code lengths
were written, simple or not, with the repeat codes and the maximum
symbol) and each field's value is coded; the pixels as what they are: a
literal (green, red, blue, alpha: through a pixel model with the
neighbours in the same image, the green of the same pixel, and the
previous frame's image of the same size), a copy (length and distance,
prefix symbols and extra bits) or a cache reference. Extracting walks the
same fields and writes each symbol with its own code, under the same code
lengths: the same bits, by construction.

One walk checks a stream (a stream it refuses stays as bytes), encodes it
and decodes it, so the three cannot disagree. The pixel values are
context only (the transforms are not undone): an error there would cost
compression, never exactness.

Records whose data is the same as an earlier record's of the same kind
(a repeated frame: an animation that holds still, a cursor that comes
back) are coded as how far back that record is, for every format taken.

| 11 animated WebPs (6.0 MB: 7 lossless; 4 lossy with lossless alpha) | total | |
|---|---|---|
| PAIA 0.0.6 (everything as plain bytes) | 5,349,438 | 89.61% |
| PAIA 0.0.7 | 4,948,533 | **82.90%** |
| xz -9e | 5,312,648 | 88.99% |

Made with gif2webp (lossless, lossy, mixed, `-m 6`) and ffmpeg's libwebp
from the GIFs and videos of the sample corpus, plus its two animated
WebPs; each came back the same. The lossless frames are 4 to 15% smaller
than VP8L made them.

### A canvas for VP8L frames

Animated WebPs made from GIFs are palette images, a frame at an offset,
blended over the ones before, with what did not change made transparent.
So, as for GIF, the frames are composed on a canvas, in colours: each
frame's palette (the colour-indexing transform's table, its entries
differences from the one before) gives its colours, a transparent pixel
of a blended frame leaves the canvas as it was, and a disposed frame's
rectangle is cleared before the next one. Each pixel then has, as
context, which index of this frame's palette the canvas shows there
(packed as the pixel packs its indices), together with the palette's
transparent index; and the choice of a literal, a copy or a cache
reference sees whether the canvas has an index there, and whether it is
the transparent one or the left pixel's.

On 4 lossless animated WebPs (1.2 MB): 1,071,624 -> 1,031,558 (-3.7%);
on the 11 animated WebPs, 81.00% -> 78.46%. (The predictor transform's
mode as a context too: these frames have none, so it changed nothing
there.)

### Pixels first (stream version 9)

Coding a VP8L stream's symbols as they come pays for the encoder's
choices over again: each copy's distance, each literal. So the main image
of a stream is now coded before its symbols, as a picture, and the
symbols after it, knowing every pixel:

- **A palette image** (the colour-indexing transform alone): its indices,
  unpacked, through GIF's pixel model (the canvas under each pixel as this
  palette's index, the transparent index of a blended frame, the period).
  Only green holds the index: a literal's alpha, red and blue are still
  coded as before.
- **True colour and alpha planes** (the predictor, the colour transform,
  subtracting green, in any order): the transforms are undone, as libwebp
  1.5.0 undoes them, and the colours go through the true-colour model of
  ANI's 32-bit cursors (`CodeTrueImage`), green before red and blue, with
  three more contexts: what the stream's own predictor says for this
  pixel. Where a frame is transparent, libwebp sets the colours to that
  prediction, so they cost nothing. The encoder takes this path only
  when doing the transforms again gives the stream's image back.
- **The symbols, knowing the pixels**: a literal's known channels and a
  cache reference cost nothing (a palette image's cache reference: which
  entry of that green, almost always the only one); a copy is coded as
  near or far, its length (or "as long as the pixels allow"), then which
  distance, as a rank among those where the pixels match that long: near,
  in the order of VP8L's 120 codes around (the first one in 98% of
  them); far, along a chain of earlier places with the same three pixels,
  the latest first. The choice of a literal, a copy or a cache reference
  sees how long a copy could be, and what a literal and the cache's entry
  would cost in the codes. The stream puts a copy's length before its
  distance; extracting writes them in that order.
- **The prefix codes, knowing the pixels**: the pixels are coded before
  the codes too. Each code length is coded with what the group's pixels
  say of that symbol (absent, or about -log2 of its share; for the colour
  cache's entries, how many pixels the cache could give, from a cache run
  over the pixels alone: it holds the last pixel of each slot, whatever
  token gave it), the run of absent symbols ahead (for the repeat codes),
  and the length the symbol had in the last code of its kind. The code
  length code's lengths see the last ones of their kind.

| the benchmark's WebP set (17 files, 14.4 MB) | total | |
|---|---|---|
| version 9 before | 12,325,095 | 85.45% |
| palette images, pixels first | 11,886,765 | 82.41% |
| true colour and alpha planes too | 11,476,662 | 79.57% |
| the codes and the token's type knowing the pixels | 11,434,383 | 79.27% |
| the true-colour model's blend and mixers (ANI) | **11,326,268** | **78.52%** |

paq8px -8 does not read WebP: 94.93% on this set. Lossless frames made
from GIFs: ff_statue 79.2% -> 66.5%, ff_example2s 79.9% -> 63.3%; the
alpha planes of abydos.webp 88.4% -> 65.0%, ffmpeg_lossless 93.9% ->
66.9%, test.webp (a painting, 42% transparent) 89.1% -> 83.4%. A photo
(test_webp_js) gains little: 96.9% -> 95.4%. The lossy VP8 data is
untouched (`paiavp8.pas`).

## WebP (`pas/paiavp8.pas`): VP8

Lossy frames are VP8 key frames: a header and partitions, each a
boolean-coded stream (binary arithmetic coding with 8-bit probabilities):
the first with the frame header, the coefficient probabilities and each
macroblock's modes, the others with the coefficients' tokens. A boolean
decoder given the right probabilities and an encoder given the same
decisions with the same probabilities are exact inverses. So each decision
is read with its probability, as libwebp reads it, and coded by a model
that mixes that probability with what VP8 does not look at: the
coefficients at the same place in the blocks above and to the left (the
idea of Lepton and packJPG), how many are non-zero so far in the block,
the last one's size, its place. Extracting writes the decisions again with
libwebp's own boolean writer: the bytes come back equal up to each
partition's end, and on libwebp's streams usually to the last byte; what
differs there (another writer's flush, bytes past the end) is kept.

A wrong context, or a wrong table, could only make a decision be read with
another probability and written again with that same one: it would cost
compression, never exactness.

| 11 animated WebPs | total | |
|---|---|---|
| PAIA 0.0.7 (VP8L) | 4,948,533 | 82.90% |
| PAIA 0.0.8 (and VP8) | 4,835,369 | 81.00% |
| PAIA 0.0.9 (VP8 contexts, a canvas for VP8L) | 4,683,816 | 78.46% |
| PAIA 0.0.11 (learning rates) | 4,610,306 | **77.23%** |
| xz -9e | 5,312,648 | 88.99% |

Lossy frames come out 4 to 9% smaller (sample1.webp, a still: 9.1%).

Then, on 7 WebPs with lossy frames (3.3 MB), measured one change at a
time: the neighbours' non-zero counts, the magnitudes above and to the
left apart rather than summed, and the macroblock's quantizer as contexts
(-1.25%); a mixer chosen also by the non-zeros so far, and a second
adaptive probability map (-0.3%); the mixer learning at a quarter of the
rate (-0.6%). In all 2,466,668 -> 2,420,168 bytes (-1.9%). A slower rate
still, or counters adapting more slowly or faster, did not help. The
8 WebPs of the sample corpus, stills included: 86.96%, xz 93.89%.

Not yet good:
- **Files that are not GIF** (or the non-GIF part of one): orders 0-3 lose
  to xz on some (an Inventor file, a Windows resource).
