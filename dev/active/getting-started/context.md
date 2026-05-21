# Context: Comic Strip Tool Design Discussion

## Origin

The project grew out of a conversation that started with "can you draw Peanuts
characters in CSS?" and evolved into a more interesting question: can we build
a text-driven tool for generating comic strips in the spirit of David Rees's
*Get Your War On* (2001–2008), where the same clip-art figures are reused panel
after panel and all the meaning is carried by the dialog — but with the
compositional variety of Wally Wood's *22 Panels That Always Work*?

Get Your War On's joke was visual sameness: identical clip-art office workers,
phone-to-ear, panel after panel, with rage in the words. Wood's 22 Panels is
the opposite move: a one-sheet (circulated at EC/Mad, later popularized by
Larry Hama) showing 22 compositional templates for talking-heads scenes —
extreme close-up on one eye, over-the-shoulder two-shot, silhouette against a
window, low-angle from the floor, hands-only, etc. The pitch: two people
talking doesn't have to be boring if you vary the framing.

The combination is: Rees's clip-art repetition crossed with Wood's framing
variety. Same character appears in extreme close-up, then in silhouette, then
from below — recognizably the same figure, just framed differently. Meaning
still carried by dialog, but visual rhythm comes from camera position.

## Audience and constraints

The user is an experienced developer but new to modern JavaScript / TypeScript
/ web stacks. Documentation should assume software engineering literacy but
not assume familiarity with the modern web ecosystem. The user works
primarily on mobile but will move this project to a PC and use Claude Code to
build it.

Hard rule the user established: **no copying of specific copyrighted styles or
characters.** "Inspired by" is fine; trademark-character lookalikes are not.
Styles must be defined by formal qualities (line weight, proportion, palette,
shading) rather than by reference to specific properties. Internal comments
may note inspirations, but the style names and parameters stand alone.

## Format targeting: daily strips

This was clarified late in the design conversation and matters more than it
sounds. The tool targets **daily newspaper-style strips** as the primary
format — 4 panels in a single horizontal row. Sunday strips (more panels, 2-3
rows) are a v1.1 feature. Full comic book pages (irregular layouts, page
composition, splash panels) are out of scope.

This decision simplifies several things:

- Panel layout is a known small grid, not arbitrary page composition.
- Panel aspect ratio is roughly known (slightly taller than wide for
  newspaper-column constraints).
- Default-framing selection can prefer framings that fit daily-strip
  aspect ratios.
- Per-panel size variation is not a v1 feature and not a v1.1 feature.
- Reading rhythm is "build to punchline in last panel" — GYWO's rhythm.

## Architectural decisions made

**Text-driven, not GUI.** The user wanted scriptable input from the start.
YAML chosen as the format: handles nesting (cast → panels → dialog), tolerates
apostrophes and punctuation in dialog strings, supports comments, is forgiving
to hand-edit. JSON considered and rejected as too noisy. TOML rejected for
awkward nested lists. Custom DSL rejected as more work than it's worth.

**Two tools, separate concerns.**

1. **Figure generator** — reads a cast definition file, outputs a set of
   reusable SVG figures (one per character).
2. **Comic renderer** — reads a script file, references figures by name,
   applies Wood framings, renders panels.

The output of (1) feeds (2). This separation means figures are portable files
that can be version-controlled, shared, and substituted. The same script can
render with different casts; the same cast can act in different scripts.

**Procedural generation only.** AI image generation was explicitly ruled out.
Templates parameterized by formal qualities, filled with values from the cast
definition.

**Multi-output from a single source.** The renderer emits HTML by default but
can also emit PNG via headless browser screenshot, with named presets for
common social media sizes. This was added when the user raised the
consumption question — comics need to land on Twitter, Bluesky, Mastodon,
Instagram, not just as web pages. MP4 slideshow output (for TikTok/Reels/
Shorts) is on the roadmap but not v1.

**Multi-speaker panels supported.** The script format uses `speakers: [a, b]`
to indicate who's *visible* in the panel. Dialog is an ordered array of
`{speaker, type, text}` entries, where `type` is one of
`speech | thought | whisper | shout | monologue`. This lets a single panel
carry back-and-forth between characters and distinguishes a thought from a
shout from a whisper in the data — which v1 renders as caption styling and
v1.1+ renders as differently-shaped speech bubbles. The shape was borrowed
from a YAML template circulating for AI-driven web manga storyboarding;
the AI-only parts (lighting, bubble-style strings, image-gen knobs) were
discarded. If multi-speaker proves too complex in practice, fall back to
single-figure panels.

**Wood framings as composable transforms.** Each of Wood's framings is a
function that takes a base SVG figure and applies a viewBox crop plus optional
transforms — close-up = zoomed viewBox on head, low angle = scaleY + skew,
silhouette = fill paths black, etc. Same figure, dramatically different
treatment by framing.

**Default framing when unspecified.** Script can specify `framing: silhouette`
per panel; if absent, the tool picks one. Strategy: random selection but
avoid repeating the previous panel's framing, and bias toward framings
appropriate for the panel aspect ratio. Deterministic via a `--seed` flag.

**Non-figure framings deferred.** Wood's sheet includes a few non-figure
panels (a high shot of a car, environmental shots of doors and windows, a
hands-on-object close-up). Supporting these well requires a props system —
cars, doors, phones as first-class entries in the cast file with per-style
templates. That's a v1.1 feature. The v1 framing set is filtered to ones that
work on figures alone.

## Style vocabulary decisions

The user wanted style descriptions that are meaningfully distinct from each
other, repeatable, and do-able procedurally. We developed a shared formal
vocabulary across all styles, decomposed candidate references into formal
profiles, and tested distinctness.

Shared formal axes (the parameter space every style is defined in):

- Line weight (none / thin-uniform / medium-uniform / thick-uniform / variable)
- Line quality (clean-vector / slightly-wobbly / loose-gestural)
- Fill approach (none / flat-color / flat-with-shadow / hatched / cross-hatched)
- Proportions (realistic / slightly-stylized / heavily-stylized / iconic-reduced)
- Head-to-body ratio (realistic ~1:7 / cartoony ~1:4 / chibi ~1:2)
- Facial detail (full / simplified / dot-and-line / minimal / none)
- Palette (full-color / limited-palette / monochrome / black-and-white-only)

Styles considered:

- **Mid-century reduced cartoon** (Peanuts-inspired): very doable.
- **Ligne claire** (Tintin-inspired): very doable.
- **Pictogram** (IKEA / airline safety / Isotype): very doable.
- **Corporate Memphis** (startup-landing-page-ish): very doable, and lands in
  the GYWO register — current corporate visual lingua franca, which makes the
  register-clash with absurd dialog work the same way 2000s clip-art did.
- **Manuscript illustration** (medieval marginalia): style alone is doable,
  but the comedy lives in iconography (knights vs snails) that can't be
  procedurally generated. Deferred to v1.1.
- **Golden Age comics**: doable, deferred.
- **Manga**: not really one style. Shōnen/shōjo/4-koma are formally distinct,
  and what makes manga *look* like manga in most readers' eyes is the
  inking conventions (screentone, speed lines, sweat drops) and irregular
  panel layouts, not just the figures. If added later, 4-koma is the right
  starting point. Deferred.
- **Kirby-inspired**: linework templatable, dynamism (poses, crackle) isn't.
  Skipped, probably permanently.
- **Barsotti-inspired** (gestural ink): hand-line quality is the whole point.
  Procedural generation produces clean math curves. Skipped, probably
  permanently.
- **Underground comix** (Crumb-adjacent): hand-drawn line quality required.
  Skipped, probably permanently.

Three general failure modes for procedural style generation emerged:

1. **Barsotti problem.** Style depends on un-templatable line quality.
2. **Kirby problem.** Style is templatable but the *poses/energy* aren't.
3. **Manuscript problem.** Style is templatable, but the funny *iconography*
   isn't part of the style — it's editorial choices per drawing.

## Style vocabulary chosen for v1

Four styles, maximally distinct on the formal axes:

| Internal name | Inspiration (note only) | Profile | Register |
|---|---|---|---|
| `ligne-claire` | Tintin-ish | thin uniform line, flat color w/ minimal shadow, ~1:6 proportions, simplified face, full color | clean adventure |
| `reduced-cartoon` | Peanuts-ish | medium line, flat color, ~1:3 proportions, dot-and-line face, limited palette | warm comedic |
| `pictogram` | IKEA-ish | outline only, no face, monochrome + one accent, iconic proportions | deadpan corporate-instructional |
| `corporate-memphis` | startup-landing-page-ish | medium line, flat color, blocky bodies, oversized hands, muted teal/coral/mustard palette | smug optimistic corporate |

Pictogram and Corporate Memphis are both "corporate" but in completely
different registers — pictogram is cold-instructional (airline safety card),
Corporate Memphis is warm-optimistic-condescending (your bank app telling you
to feel good about overdraft fees). Not redundant.

## Output and consumption

This was the most consequential late addition. The user noted that the
original plan (HTML output only) didn't naturally support social media or
short-form video, which is where strips of this kind actually find an
audience.

Decision: the tool emits **multiple formats from a single source**.

- **HTML** (default): static file, self-contained, viewable in browser,
  hostable anywhere.
- **PNG** (via headless browser screenshot): for Twitter/Bluesky/Mastodon/
  Instagram. Named size presets (`twitter`, `instagram-square`,
  `instagram-portrait`, `mastodon`).
- **MP4 slideshow** (deferred to roadmap): each panel shown ~2s, dialog
  appearing as it shows up, for TikTok/Reels/Shorts. Requires FFmpeg
  integration.

The multi-output architecture is a v1 decision; PNG is in v1; MP4 is on the
roadmap.

## What the user is forgetting / things worth knowing

These came up explicitly as gotchas during design:

1. Some styles survive Wood framings better than others. Pictogram silhouettes
   are already silhouettes; the silhouette framing becomes near-redundant on
   them. Worth handling gracefully — either skip or substitute.
2. Style consistency across a cast: parameter knobs (hair, outfit, fur
   pattern) must work on every character type in that style. Honest v1
   limitation: humans well-supported; animals (cat/dog/bird/small mammal)
   adequately supported; anything exotic deferred.
3. A "reference sheet" output (render the full cast in a style, side by side)
   is valuable for evaluating style output before committing a whole comic
   to it.
4. PNG output via headless browser introduces a real dependency (Playwright
   or similar). It's the right tradeoff but worth knowing.
5. Daily strip aspect ratios constrain framing choices — `low_angle` and
   `two_shot` want wider panels; `extreme_closeup_eye` wants tall. The
   default-framing picker should account for this.
6. The four v1 styles are ones the user can clearly imagine writing dialog
   for. Deferred styles (manuscript, manga, golden-age) are the ones where
   the user expressed uncertainty about their own use. Building speculatively
   risks unused features.
