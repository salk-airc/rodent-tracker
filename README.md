# rodent-tracker

A TypeScript engine for tracking a rodent in overhead behavior video, in the browser or in Node.
It decodes the video, detects the animal, fits the arena, finds zone events, computes each test's
measures, and records whether every value is automatic, imported or corrected by a person.

It has no UI. The apps built on it (upload, calibration, review, project files, exports) are in
[salk-airc/tracking-platform](https://github.com/salk-airc/tracking-platform).

It is early. The code comes from two Barnes maze apps and is being generalized so each behavior
test is a small plugin on one engine.

## Use

```ts
import { CONFIDENT_FIT, findBoxArena } from 'rodent-tracker/arena/find/index';
import { buildBackground } from 'rodent-tracker/image/background';
import { openField } from 'rodent-tracker/paradigms/open-field/index';
import { reportRows } from 'rodent-tracker/paradigm';

const background = await buildBackground(source);
const fit = findBoxArena(background.image, { widthCm: 40, heightCm: 40 });
const arena = fit.arena && fit.confidence >= CONFIDENT_FIT ? fit.arena : await askSomeoneToPlaceIt(fit);
const result = await openField.analyze(source, { arena }); // track, then score
reportRows(openField, openField.report(result)); // [{ id, label, unit, definition, value, complete }, …]
```

Each paradigm finds or is given an arena, tracks the animal in it (or takes positions from SLEAP,
DeepLabCut or another tracker), and returns its measures in a common report form. How that works,
plus time bins, arm mazes, detectors, arenas and the source layout:
[docs/ENGINE.md](docs/ENGINE.md).

| Paradigm | Id | Arena finder | Status |
|---|---|---|---|
| Barnes maze | `barnes-maze` | `findBarnesArena` | Scoring from Simon's app; its project files, review and exports are in tracking-platform |
| Open field | `open-field` | `findBoxArena`, or `findRoundArena` for a round one | Checked on synthetic video; needs real IVSS video |
| Elevated plus maze | `elevated-plus-maze` | Landmarks, placed by hand | Checked on synthetic video; no head dips yet |
| Y-maze spontaneous alternation | `y-maze` | Landmarks, placed by hand | Checked on synthetic video |
| Fear conditioning | `fear-conditioning` | None needed; an optional mask | Checked on synthetic video; the freezing threshold is set per rig |

## Install in another repo

The package exports its TypeScript source, so a bundler (Vite), `tsx` or Vitest compiles it with
the app. Install it from git, pinned to a commit:

```bash
pnpm add "rodent-tracker@git+https://github.com/salk-airc/rodent-tracker.git#<commit>"
```

Every file under `src/` is importable by its path (`rodent-tracker/arena/arena`), and
`tests/helpers/` as `rodent-tracker/testing/*`. Vitest needs
`server: { deps: { inline: ['rodent-tracker'] } }` so it compiles the package's `.ts` files.

## Develop

Needs Node 22 or later and pnpm. The sample-clip tests and tools also need `ffmpeg` and `ffprobe`.

```bash
pnpm install
pnpm test        # unit tests; the sample-clip tests skip until you run `pnpm samples`
pnpm typecheck
pnpm samples     # download the 3 sample clips into data/barnes-maze/
pnpm regress     # re-run the sample clips and compare the scoring with outputs/barnes/
pnpm analyze     # re-run them and rewrite outputs/barnes/
pnpm benchmark   # compare detectors on the sample clips (--write updates docs/BENCHMARK.md)
```

The sample clips come from the AIRC [RSE take-home](https://github.com/salk-airc/rse-takehome-2026),
downloaded from a pinned commit and checked by SHA-256 ([data/barnes-maze/README.md](data/barnes-maze/README.md)).
`regress`, `analyze` and `benchmark` download them if they're missing.

## Origins

Based on [salk-airc/barnes-maze](https://github.com/salk-airc/barnes-maze) by Simon Dräger,
imported at commit `3fef1c5`. The `silhouette-taper-v1` detector is the tracker from the AIRC
Barnes Maze Review app.

## License

MIT, see [LICENSE](LICENSE).
