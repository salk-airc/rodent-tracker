# How the engine works

## Paradigms

A paradigm (one behavior test) joins the engine's three parts:

1. Arena (`src/arena/`): where the apparatus is in the image and how pixels map to
   centimeters. A finder proposes it from the empty-arena background and the apparatus's
   real size, with a confidence; a person confirms it, or places it by hand from the
   layout's landmarks.
2. Tracking (`src/tracking/`, `src/detect/`): where the animal is each frame. Found in the
   video (`trackInArena`), or taken from another tracker such as SLEAP, DeepLabCut or a
   camera that tracks on board (`trackFromPositions`). Both give the same `ArenaTrack`.
3. Scoring (`src/paradigms/`): the test's measures from the arena and the track. Every
   paradigm also returns them in one common form (`report`): each metric's id, label, unit,
   one-line definition, value, and whether the value is complete. An app can show and
   export any test without knowing it.

Open field, plus maze and Y-maze are `ArenaParadigm`s, with `score(track, config)` besides
`analyze`. A new paradigm is an arena template, its metric definitions, a `score` and a
`report`; `src/paradigms/open-field/` is the smallest complete one.

### Time bins and imported tracks

Any arena paradigm also scores per time bin (per minute, say), and scores tracks from
another tracker without the video:

```ts
const track = await trackInArena(source, arena);
binReports(openField, track, { arena }, 60); // [{ startS: 0, endS: 60, report }, { startS: 60, … }, …]

const imported = trackFromPositions(sleapPositions, arena, { sourceId: 'sleap' }); // image px, or { space: 'world' }
openField.score(imported, { arena });
```

An entry belongs to the bin it happens in. An animal sitting in a zone across a bin edge
isn't counted as entering again, and latencies are from the start of the bin
(`binReports` in `src/paradigm.ts`).

### Arm mazes

Arm mazes come from `armMazeLayout` in `src/arena/armMaze.ts`, with `elevatedPlusMaze()` and
`yMaze()` on top (an 8-arm radial maze is the same call). Each layout lists landmarks
(arm-end corners and tips) in world cm. An app can calibrate from clicks on the first frame:

```ts
const layout = yMaze({ armLengthCm: 35, armWidthCm: 5 });
const calibration = homographyFromPoints(clicks.map((image, i) => ({ image, world: layout.landmarks[i].world })));
const result = await yMazeAlternation.analyze(source, { arena: { ...layout, calibration } });
result.summary.sequence;       // ['A', 'B', 'C', 'A', …]
result.summary.alternationPct; // alternations / (entries − 2) × 100
```

Entries in both mazes are the smoothed body center crossing into an arm and staying 0.2 s.
`entryMarginCm` moves the arm line further out, which comes closer to an all-four-paws rule.

### Fear conditioning

Freezing is scored from frame-to-frame motion alone, following ezTrack's freeze analysis
(Pennington et al. 2019), so a side-on camera works. The method and the calibration of the
motion cutoff are in `src/tracking/motion.ts`.

## Detectors

A `Detector` (`src/detect/types.ts`) turns each decoded frame into a body, nose and tail
position. Everything downstream sees only its output, so detectors can be swapped and
compared on the same video.

| Detector | From | Default |
|---|---|---|
| `dark-blob-v1` | Simon's Barnes maze app | yes |
| `silhouette-taper-v1` | The AIRC Barnes Maze Review app (pixel-budget detection, full-resolution nose taper, orientation continuity, a written reason for every doubtful frame) | |

[BENCHMARK.md](BENCHMARK.md) compares them on the sample clips.

Detectors look for an animal darker than the floor. For an albino mouse on a dark floor, pass
`animalContrast: 'lighter'` to any paradigm (including Barnes), or `'either'` for mixed or mottled
contrast; the frames are transformed so the animal reads as darker (`src/image/contrast.ts`).
Finders take `floor: 'dark'` for a dark floor in a lit room.

Detector sizes were tuned on adult mice in the sample clips at about 4.7 px/cm. Camera scale
(`sizeScaleFor(pxPerCm)`) and rodent morphology (`AnimalProfile`: `MOUSE_PROFILE`, `RAT_PROFILE`,
`JUVENILE_MOUSE_PROFILE`, `SHORT_TAILED_PROFILE` in `src/detect/scale.ts`) scale independently.
The Barnes pipeline leaves camera scaling off by default (`scaleSizesToCalibration`) so its
regression outputs stay fixed.

## Arenas and zones

An arena (`src/arena/`) is a boundary shape (circle, rectangle, polygon or annulus), a
calibration from image px to world cm (two points a known distance apart, or a homography
from four or more for a camera at an angle) and named zones in world cm. A template such as
a 40 × 40 cm open field with its center square is written once and fitted to each camera by
calibration alone. Zone measures and their rules for tracking gaps and line flicker are in
`src/arena/zoneMeasures.ts`.

A finder (`src/arena/find/`) returns an `ArenaFit`: the placed arena, a confidence from 0
to 1, the image points it rests on, and warnings. Below `CONFIDENT_FIT` (0.6), have someone
check it. `findRoundArena` needs only the diameter; `findBoxArena` matches the floor's four
corners to the box's width and height, so a camera at an angle still measures true
centimeters. `findBarnesArena` returns the Barnes maze's own fitted geometry (`MazeGeometry`)
alongside the same maze as an engine arena (platform boundary, a zone per hole).

## Layout

| Path | What it is |
|---|---|
| `src/video/` | Frame sources: WebCodecs in the browser, ffmpeg in Node |
| `src/image/` | Image operations and the empty-arena background |
| `src/detect/` | Detectors, their default settings and size scaling |
| `src/tracking/` | The pixel pass every paradigm shares, arena tracks, motion and freezing |
| `src/arena/` | Shapes, calibration, zones, zone measures, arm-maze layouts and finders |
| `src/io/` | CSV, XLSX, and DeepLabCut/SLEAP pose CSV import/export |
| `src/paradigm.ts` | The `Paradigm` interface apps program against, and the common report |
| `src/paradigms/` | One folder per paradigm; nothing outside it imports from it |
| `tools/` | Sample download, regression and benchmark scripts |
