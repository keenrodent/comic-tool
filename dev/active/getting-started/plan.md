# Plan: Text-Driven Comic Strip Tool

## Goal

Build a pair of tools that let a developer write daily-strip-format comics as
text files and render them to multiple output formats (HTML, PNG for social
media). The aesthetic borrows from Get Your War On (clip-art repetition,
dialog-driven meaning) and Wally Wood's *22 Panels That Always Work*
(compositional variety from fixed figures). Both tools must be scriptable,
version-controllable, and runnable without a server.

## Non-goals

- A GUI editor. Text in, files out. (May add a preview server later.)
- AI-generated figures. Procedural templates only.
- Pixel-perfect mimicry of any specific artist's style or any trademarked
  character. Styles are defined by formal qualities, not by reference.
- Mixing styles within one comic in v1.
- Sunday-strip and full-page layouts in v1 (Sunday in roadmap; full pages
  out of scope).
- Per-panel size variation. Daily-strip convention is uniform grid.
- A server-rendered web app. Static file output, hostable on any
  static-file host.

## Format target

**Daily strip primary.** 4 panels in a single horizontal row. This is the GYWO
form factor and the punchier comedic rhythm. Panels are roughly square or
slightly taller than wide.

Sunday strips (more panels, multiple rows) are explicitly v1.1.

## Architecture

### Two tools, one repo

```
comic-tool/
├── packages/
│   ├── figure-gen/        # Reads cast.yaml, outputs SVG files
│   ├── comic-render/      # Reads script.yaml + SVG, outputs HTML/PNG
│   └── shared/            # Schemas and types used by both
├── styles/                # Style definitions, shared by both packages
│   ├── ligne-claire/
│   ├── reduced-cartoon/
│   ├── pictogram/
│   └── corporate-memphis/
├── examples/
│   ├── office-life/       # Sample cast + script
│   └── ...
└── README.md
```

### Data flow

```
cast.yaml ──► figure-gen ──► figures/*.svg + manifest.json
                                  │
                                  ▼
script.yaml ──────────────► comic-render ──► comic.html
                                        └──► comic.png (per format preset)
```

Two stages, both pure functions of their inputs. No state, no database.

### Technology choices

- **TypeScript** for both tools, run with Node.js. Strong typing helps because
  the style/cast/script schemas have a lot of structure. Claude Code handles
  TS fluently.
- **YAML parsing** via the `yaml` npm package. Good error messages, supports
  comments and multi-line strings.
- **Schema validation** via `zod`. Small dependency, dramatically better
  error messages than hand-rolled validation.
- **SVG generation** by direct string templating. No SVG library needed; the
  output is structured and predictable.
- **HTML output** as a single self-contained file with inlined SVG and inline
  CSS. No external dependencies, no build step required for the *output*.
- **PNG output** via `playwright` headless browser. Loads the HTML, takes a
  screenshot of the comic element at the requested dimensions. Playwright
  was chosen over Puppeteer because it has better cross-platform reliability
  and is actively maintained by Microsoft.
- **CLI via `commander`**. Both tools are invokable as `figure-gen cast.yaml
  -o figures/` and `comic-render script.yaml -o comic.html` or `comic-render
  script.yaml --format png --preset twitter -o comic.png`.
- **Monorepo** via npm workspaces. Simpler than separate repos for this
  scale and lets both packages share style definitions.
- **Testing** via `vitest`. Fast, ESM-native, good defaults.
- **Path primitives** via `d3-path` and `d3-shape`. Don't pull the full
  d3 bundle — just the path-builder packages. They give you composable,
  typed, deterministic builders (`line()`, `curve()`, `arc()`) that
  return SVG `d` strings. The figure templates in each style become
  small functions composed of these primitives rather than hand-written
  `<path d="...">` literals. (Mental model worth absorbing from the
  d3-shape README even if the runtime usage stays minimal.)
- **Hand-drawn line quality** via `rough.js`. MIT, ~20KB, mature.
  Wraps SVG paths in a parameterized roughness/bowing/hachure filter.
  This is how the style axis `line-quality: slightly-wobbly` and
  `loose-gestural` get implemented — pass the clean path through
  rough.js with style-specific roughness settings. The
  `clean-vector` value is just "don't run it through rough.js."
  Excalidraw uses this; so does comicgen. Solves the partial Barsotti
  problem (you escape clean-vector-only land without needing actual
  hand-drawn input).

### Schema overview

**Cast file** (`cast.yaml`):

```yaml
style: reduced-cartoon

cast:
  bob:
    type: adult_male
    skin: "#d4a574"
    hair: { style: short, color: "#3a2718" }
    outfit: { top: "#4a6fa5", bottom: "#2a2a2a" }

  cinder:
    type: cat
    breed: tabby
    fur: { base: "#a0826d", pattern: stripes }
```

**Script file** (`script.yaml`):

```yaml
cast: ./figures/        # Where figure-gen wrote its output
layout: daily           # 4-panel single row. Future: sunday, custom.

panels:
  - speakers: [bob]
    framing: extreme_closeup_eye
    dialog:
      - speaker: bob
        type: speech     # speech | thought | whisper | shout | monologue
        text: "Did you see the memo?"

  - speakers: [bob, cinder]
    # no framing — tool picks one
    dialog:
      - speaker: cinder
        type: thought
        text: "I have been trying not to."
      - speaker: bob
        type: speech
        text: "Cinder?"
```

**Style files** export a style definition object:

```ts
export const reducedCartoon: Style = {
  name: "reduced-cartoon",
  lineWeight: "medium-uniform",
  lineQuality: "clean-vector",
  fill: "flat-color",
  proportions: "heavily-stylized",
  headToBodyRatio: 0.33,
  facialDetail: "dot-and-line",
  palette: "limited",
  templates: {
    adult_male: renderAdultMale,
    cat: renderCat,
    // ...
  },
};
```

Each style provides render functions per character type.

### Wood framings

Implemented as named transforms. Each takes the base SVG plus figure
metadata (bounding boxes for head, eyes, mouth, hands) and returns a
transformed SVG.

v1 framings (figure-friendly subset of Wood's 22):

1. `wide_shot` — full figure, default viewBox
2. `medium_shot` — waist up
3. `closeup` — head and shoulders
4. `extreme_closeup_eye` — single eye
5. `extreme_closeup_mouth` — mouth area
6. `low_angle` — wide shot with scaleY + slight skew
7. `high_angle` — wide shot from above
8. `silhouette` — fill all paths black, plain background
9. `silhouette_window` — silhouette over a bright rectangle
10. `over_the_shoulder` — two-figure composite, foreground cropped
11. `two_shot` — two figures side by side, medium shot
12. `hands_only` — crop to hand bbox
13. `back_of_head` — figure rotated 180°
14. `dutch_angle` — any framing wrapped in ~12° rotation

Non-figure framings (Wood's car shot, environmental shots, hands-on-object)
require a props system and are deferred to v1.1.

### Output formats

Single render pipeline emits to multiple formats:

- `--format html` (default): Single self-contained `.html` file.
- `--format png`: Headless-browser screenshot of the HTML output.
- `--preset <name>` with png format: Named size preset. Initial set:
  - `twitter` (1200×675)
  - `instagram-square` (1080×1080)
  - `instagram-portrait` (1080×1350)
  - `mastodon` (1500×500)
  - `bluesky` (1200×675, same as Twitter)
  - `default` (1200×800)

The PNG path renders HTML internally then screenshots. The HTML and PNG
outputs are visually identical at their respective sizes; the only
difference is whether the output is a live web file or a flat image.

## Build order (rationale)

Build the figure generator first, because the renderer depends on its output.
Within the generator, build one complete style end-to-end before adding a
second — this surfaces architectural issues early. `reduced-cartoon` is the
warmest, most legible style and easiest to eyeball for correctness, so it
goes first.

After figure-gen produces good output in one style, build comic-render
against that output. Get HTML output working first with a basic grid before
adding framings. Add framings one at a time, starting with the simplest.

PNG output goes in after HTML and framings are working — once we have good
HTML we can screenshot it.

Then add the remaining three styles by replicating the `reduced-cartoon`
template structure with different parameters.

## Success criteria for v1

- A script file plus a cast file produce a viewable `comic.html` with no
  manual steps beyond `figure-gen` then `comic-render`.
- The same script renders to PNG at all named size presets, each
  visually correct for its target platform.
- All four styles produce visibly distinct output from the same cast and
  script.
- Wood framings produce visibly distinct output from the same figure within
  a style.
- A "reference sheet" command exists for evaluating style output.
- The example comic in `examples/office-life/` runs end-to-end in all four
  styles, producing four distinct comics from one script.
- README explains the format well enough that another developer could write
  their own script without reading the source.

## What's explicitly out of v1

These are tracked in `roadmap.md` for triage. Brief list:

- Sunday-strip layout.
- Props/accessory system.
- Non-figure Wood framings (car shot, environmental).
- MP4 slideshow output for short-form video.
- Manuscript, Golden Age, manga styles.
- AI or hand-drawn figure sources.
- Smart framing selection based on dialog content.
- Style mixing within a comic.
- Web preview server with live reload.
- Speech bubbles (v1 uses captions; v1 *does* carry a `type` per dialog
  entry — speech / thought / whisper / shout / monologue — so the data is
  ready when bubbles arrive). The v1 caption renderer can render `type`
  as a small visual hint (italic for `thought`, all-caps for `shout`,
  etc.).
- Empty/environmental panels with no figures.
