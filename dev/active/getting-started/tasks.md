# Tasks: Comic Strip Tool Implementation

Concrete steps for building v1. Designed to be worked through top to bottom
in Claude Code, with each phase producing something testable before moving
on.

Notation: `[ ]` is unstarted, `[~]` is in progress, `[x]` is done.

---

## Phase 0: Repo setup

- [ ] Create new git repo `comic-tool` (locally, then push to GitLab).
- [ ] Initialize npm workspace at the root. `package.json` declares
      `workspaces: ["packages/*", "styles/*"]`.
- [ ] Add `.gitignore` for `node_modules/`, `dist/`, `*.log`, OS junk.
- [ ] Install root dev dependencies: `typescript`, `vitest`, `@types/node`,
      `tsx` (for running TS directly without a build step).
- [ ] Configure `tsconfig.json` at root with strict mode, ESM, Node20+
      target. Each package extends it.
- [ ] Add a root `README.md` stub.
- [ ] First commit.

**Verification:** `npm install` runs clean from the root.

---

## Phase 1: Schema and shared types

- [ ] Create `packages/shared/`.
- [ ] Install `zod` and `yaml` in shared.
- [ ] Define zod schemas (and exported TS types) for:
  - `CastFile`, `Character`, `CharacterType` (union: `adult_male`,
    `older_adult_male`, `adult_female`, `child`, `cat`, `dog`, `bird`,
    `small_mammal`).
  - Per-type appearance fields (skin, hair, outfit; fur, pattern; etc.).
  - `ScriptFile`, `Panel`, `Layout` (initially just `daily` preset),
    `FramingName` (union of the 14 v1 framings). Two of our framing
    names are domain-specific stand-ins for industry-standard terms;
    accept either spelling in the schema and treat them as aliases:
    `hands_only` ≡ `insert` (the industry term for a tight crop on
    a hand or object) and `back_of_head` ≡ `reverse_angle` (the
    industry term for the shot facing away from the established
    speaker). Document both; serialize whichever the author used.
  - `DialogEntry` ({speaker, type, text}) where `type` is the union
    `speech | thought | whisper | shout | monologue`. A `Panel`'s `dialog`
    field is `DialogEntry[]` — an ordered list, so a single panel can hold
    back-and-forth between two characters. The panel's `speakers` field
    lists who is *visible*; speakers in `dialog` entries must be a subset.
  - `Style`, `LineWeight`, `LineQuality`, `FillApproach`, `Proportions`,
    `FacialDetail`, `Palette`.
- [ ] Write `loadCast(path)` and `loadScript(path)` that parse YAML and
      validate via zod, returning typed objects.
- [ ] Write unit tests covering: valid files parse, missing required
      fields error clearly, unknown fields warn.

**Verification:** `npm test -w packages/shared` passes. Two sample YAML
files (one cast, one script) load without error and produce typed output.

---

## Phase 1.5: Reading before writing figure code

Short interlude — an hour with two libraries' docs will shape the figure
template code more than any other reading. Do this *before* starting
Phase 2.

- [ ] Read the `d3-shape` README and skim `d3-path`. Goal: absorb the
      path-builder pattern. Skip the chart-specific generators (pie,
      stack); focus on `line()`, `curve()`, the curve family
      (`curveBasis`, `curveCatmullRom`, etc.), and how `d3-path` builds
      `d` strings imperatively. The mental model — "a path is a function
      of parameters" — is the load-bearing idea for every style template.
      https://github.com/d3/d3-shape
- [ ] Play with the `rough.js` interactive playground for 10–15 minutes.
      Try varying `roughness`, `bowing`, and `fillStyle` on a simple
      shape. Goal: a feel for what knobs map to what visual qualities,
      so the `slightly-wobbly` and `loose-gestural` style values can be
      defined as concrete rough.js parameter sets.
      https://roughjs.com/ (playground linked from README)
- [ ] Note in `dev/active/getting-started/` (a new `notes.md` or appended
      to `context.md`) the rough.js parameter values you'd assign to
      each non-clean style's `line-quality` value. Decide now; revisit
      after seeing real output in Phase 2.

**Verification:** You can describe in one sentence per item how each
style's line-quality value maps to a rough.js config, and you can
sketch (in prose) how `renderAdultMale` would use `d3-shape` curve
builders for the body silhouette.

---

## Phase 2: First style end-to-end — `reduced-cartoon`

This phase builds enough scaffolding to render one character in one style as
an SVG file. Everything else is hardcoded; we generalize in later phases.

- [ ] Create `styles/reduced-cartoon/` as a TS package.
- [ ] Define the `reducedCartoon: Style` object with the parameter values
      from the plan.
- [ ] Write a template function for `adult_male`. Returns an object with
      `svg: string` and `metadata: FigureMetadata` (bounding boxes for
      head, eyes, mouth, hands). The figure should be a recognizable
      cartoon: round head, dot eyes, simple line mouth, simple body, arms,
      legs. Use appearance params (skin, hair, outfit colors). Aim for
      ~1:3 head:body proportions.
- [ ] Write a template function for `cat`. Round head, simple body, ears,
      tail. Use fur params.
- [ ] Stub the other character types to throw "not implemented in this
      style yet."
- [ ] Export the style from `styles/reduced-cartoon/index.ts`.

**Verification:** A small test script writes Bob (`adult_male`) and Cinder
(`cat`) to SVG files and they render correctly in a browser. They look
like the same style as each other. They look distinct from each other.
Metadata bounding boxes are correct (overlay them visually to check).

---

## Phase 3: Figure generator CLI

- [ ] Create `packages/figure-gen/`.
- [ ] Install `commander`.
- [ ] Implement `figure-gen <cast.yaml> -o <output-dir>`:
  - Load and validate the cast YAML.
  - Look up the style module by name.
  - For each character, call the appropriate template and write
    `<name>.svg` to the output dir.
  - Write `manifest.json` listing characters, types, metadata, and the
    style used.
- [ ] Add `--reference` flag: write a single `reference.html` showing all
      characters side by side with labels. Useful for evaluating style
      output before committing a whole comic to it.
- [ ] Write sample `examples/office-life/cast.yaml` with Bob and Cinder.

**Verification:** Running `figure-gen examples/office-life/cast.yaml -o
examples/office-life/figures/` produces SVG files and a manifest. Running
with `--reference` produces a viewable HTML reference sheet.

---

## Phase 4: Comic renderer — HTML output, basic grid, no framings

Get end-to-end HTML output before adding framings or other output formats.

- [ ] Create `packages/comic-render/`.
- [ ] Implement `comic-render <script.yaml> -o <output.html>`:
  - Load and validate the script YAML.
  - Read the cast manifest from the figures dir.
  - Read each character's SVG file as needed.
  - For each panel, emit an HTML structure: a `<div>` with figures
    (inlined SVG) and a dialog block beneath.
  - Wrap in a grid container matching the layout (initially: 4 panels,
    1 row for `daily`).
  - Inline a CSS block for panel borders, dialog styling, page margins,
    daily-strip aspect ratio.
- [ ] No framings yet — every panel shows the full figure
      (effectively `wide_shot`).
- [ ] Speakers handling: one figure centered, two figures side by side,
      three+ errors out.
- [ ] Dialog rendering: caption-style block beneath each panel. Iterate
      the `dialog` array and emit one `<p>` per entry, prefixed with the
      speaker name (e.g. `BOB: Did you see the memo?`). Apply small
      type-based visual hints: `thought` → italic, `whisper` → smaller +
      muted, `shout` → bold + uppercase, `monologue` → italic + indent.
      Not speech bubbles (deferred to roadmap Tier 2).
- [ ] Write `examples/office-life/script.yaml` with 4 panels.

**Verification:** A complete daily strip renders to `comic.html`, viewable
in the browser. Characters appear, dialog appears beneath each panel.

---

## Phase 5: Wood framings

The interesting part. Implement framings as composable transforms over a
base SVG plus figure metadata.

- [ ] Define a `Framing` interface in shared: takes figure SVG, figure
      metadata, and returns transformed SVG.
- [ ] Implement the 14 v1 framings, in roughly this order of simplicity:
  - [ ] `wide_shot` (identity)
  - [ ] `medium_shot` (crop to upper 60% via viewBox)
  - [ ] `closeup` (crop to head region via metadata)
  - [ ] `extreme_closeup_eye` (crop tight to eye bbox)
  - [ ] `extreme_closeup_mouth` (crop tight to mouth bbox)
  - [ ] `silhouette` (CSS filter: brightness(0))
  - [ ] `silhouette_window` (silhouette over bright rectangle bg)
  - [ ] `low_angle` (scaleY 1.2 + skew via transform)
  - [ ] `high_angle` (scaleY 0.85 + opposite skew)
  - [ ] `dutch_angle` (wrap any framing in rotate(±12deg))
  - [ ] `back_of_head` (closeup, rotate 180°; document monochrome
        limitation)
  - [ ] `hands_only` (crop to hand bbox)
  - [ ] `two_shot` (two figures side by side, both medium_shot)
  - [ ] `over_the_shoulder` (foreground cropped to shoulder, background
        medium_shot)
- [ ] In the renderer, respect `panel.framing` when present; otherwise
      pick one at random, biased to avoid repeating the previous panel's
      framing and to prefer framings appropriate for daily-strip aspect
      ratios.
- [ ] Add `--seed` CLI flag for deterministic random selection.
- [ ] Document each framing's interaction with each style — e.g.
      `silhouette` on `pictogram` (outline-only) becomes a thin
      silhouette outline, which has its own visual identity but is
      worth noting.

**Verification:** Running the example comic produces visibly varied
panels. Specifying framings in the script gives reproducible output;
omitting framings produces a different but plausible layout each run with
a different seed.

---

## Phase 6: Remaining character types in `reduced-cartoon`

- [ ] Implement templates for `older_adult_male`, `adult_female`,
      `child`, `dog`, `bird`, `small_mammal` in reduced-cartoon style.
- [ ] Each must return correct figure metadata for framing crops.
- [ ] Update the example cast to use a wider variety.
- [ ] Verify the reference sheet shows all types correctly.

**Verification:** `figure-gen --reference` shows a clean reference sheet
with all seven character types in reduced-cartoon style, each visibly
distinct.

---

## Phase 7: PNG output via Playwright

Add multi-format output now, before adding more styles. Once it works for
one style it works for all.

- [ ] Install `playwright` in `packages/comic-render/`.
- [ ] Add a postinstall script that runs `playwright install chromium`
      (skip if already installed). Document this in the README — it
      downloads ~120MB on first install.
- [ ] Implement `--format png` in comic-render:
  - Render the HTML output internally.
  - Launch headless Chromium, navigate to the HTML, screenshot the
    comic element at the requested dimensions.
  - Write PNG to the output path.
- [ ] Implement `--preset <name>` with these initial presets:
  - `twitter` (1200×675)
  - `bluesky` (1200×675, alias for twitter)
  - `instagram-square` (1080×1080)
  - `instagram-portrait` (1080×1350)
  - `mastodon` (1500×500)
  - `default` (1200×800)
- [ ] Support `--width N --height N` for custom dimensions, overriding
      preset.
- [ ] Handle the case where the comic's natural aspect ratio doesn't
      match the preset: white padding or scale-to-fit? Default to
      letterbox (white padding around the comic, centered). Document.
- [ ] Test with the existing example comic. Verify PNG output at each
      preset is visually correct.

**Verification:** `comic-render script.yaml --format png --preset twitter
-o comic.png` produces a 1200×675 PNG suitable for posting. Same for
other presets.

---

## Phase 8: Second style — `pictogram`

Pictogram is the simplest style formally (outlines only, no faces, no
color), so it's the next-simplest to build after `reduced-cartoon`.

- [ ] Create `styles/pictogram/`.
- [ ] Implement all seven character templates as outline-only figures.
      Each returns correct figure metadata.
- [ ] Document gotchas: the `silhouette` framing on pictogram figures
      produces a thin outline silhouette (still visually interesting,
      but different from filled-figure styles).
- [ ] Switch the example cast's `style:` to `pictogram` and regenerate.

**Verification:** Same script renders distinctively in both
`reduced-cartoon` and `pictogram`. Both look good as PNG at all presets.

---

## Phase 9: Third style — `ligne-claire`

Thin clean lines, flat color with single shadow tone, more realistic ~1:6
proportions.

- [ ] Create `styles/ligne-claire/`.
- [ ] Implement all seven character templates. More complex than
      reduced-cartoon; budget more time.
- [ ] Pay attention to flat color regions with single-tone shadow. The
      defining quality of ligne claire is the absence of cross-hatching
      — light areas and shadow areas, nothing between.
- [ ] Verify the reference sheet looks unmistakably distinct from the
      first two styles.

**Verification:** Three styles all render the same script with clear
visual identity.

---

## Phase 10: Fourth style — `corporate-memphis`

The GYWO register-clash style. Blocky bodies, oversized hands, simplified
faces, muted teal/coral/mustard palette, slightly disproportionate.

- [ ] Create `styles/corporate-memphis/`.
- [ ] Implement all seven character templates. Geometric primitives are
      the architecture — bodies are stacks of rounded rectangles and
      ellipses.
- [ ] Hands are oversized (50% larger than naturalistic), characteristic
      of the style.
- [ ] Limited palette: muted teal, coral, mustard, cream, soft gray.
- [ ] Verify reference sheet — should look unmistakably like the
      "startup landing page illustration" register without copying any
      specific corporate-illustration asset.

**Verification:** Four styles, all working. The example comic in all four
reads as four genuinely different comics, with corporate-memphis hitting
the comedic register the user wanted.

---

## Phase 11: Polish and documentation

- [ ] Write the main `README.md`:
  - Project description and inspiration (no specific copyrighted works
    named as targets).
  - Quickstart: clone, install, run example.
  - Cast file format reference.
  - Script file format reference.
  - List of supported styles with one example image each.
  - List of supported framings with one-sentence descriptions.
  - List of supported character types.
  - List of output formats and presets.
  - How to add a new character type (touch every style).
  - How to add a new style (implement templates for every character
    type).
  - Playwright install note (~120MB Chromium download).
  - License.
- [ ] Per-package README with build/test commands.
- [ ] Add 2-3 more example comics in `examples/` showing different
      styles.
- [ ] Push to GitLab. CI config optional but recommended (run tests on
      push).

**Verification:** A fresh clone on a new machine produces a working
comic by following only the README.

---

## Open questions to resolve as you build

These were left intentionally open in the design phase. Decide when you
hit them in the code:

1. **Daily-strip aspect ratio specifics.** Probably 4:5 per panel (taller
   than wide). Could go more square. Decide after seeing the first
   render.

2. **Dialog overflow.** What happens when dialog is too long for the
   panel? v1: allow overflow and document that long dialog is on the
   author.

3. **Character orientation.** Do figures face a default direction
   (always facing right)? In a two_shot, do they face each other
   automatically? This needs a `flip` transform. Implement in Phase 5
   alongside framings if it comes up.

4. **PNG letterboxing color.** White is the safe default for
   social-media presets but might look wrong on dark-mode platforms.
   Consider supporting `--background <color>` flag.

5. **Reference sheet format.** A grid of all characters in their style?
   A standardized pose for each? Decide in Phase 3.

6. **Multi-style examples.** Should the example dir contain the same
   script rendered in all four styles, or different scripts per style?
   Both have value — probably one script in all styles for direct
   comparison, plus one or two style-specific scripts that lean into a
   particular register.
