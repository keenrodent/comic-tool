# Roadmap

Post-v1 features, organized by tier. The tiers reflect a triage of "what to
work on after v1 ships." Within each tier, items are not strictly ordered —
prioritize based on what the v1 experience reveals about what's actually
needed.

The goal of having this document now is to make the v1 scope honest: things
listed here are not in v1, not because they don't matter, but because
shipping v1 first lets us decide which of these matter most based on real
use.

---

## Tier 1 — Should ship soon after v1

Items that directly extend v1 capabilities and are likely to be wanted
within weeks of using the tool seriously.

### Sunday-strip layout

Multi-row panel grids. The script's `layout:` field accepts `sunday` (a
preset — probably 3 rows of 3, or 2 rows of 4) in addition to `daily`, plus
custom layout specifications like `layout: { rows: 2, columns: 4 }`.

Why Tier 1: real users who like the daily output will quickly want longer
strips for bigger ideas. The work is moderate — mostly CSS grid changes in
the renderer, plus updated PNG presets for Sunday-strip dimensions.

Dependencies: none.

### Props / accessories system

First-class non-figure subjects: cars, phones, briefcases, doors, windows,
chairs, computers. Each is a `type` in the cast file alongside character
types, with per-style templates. Enables:

- Wood's non-figure framings (high-shot-of-car, environmental shots).
- Characters holding/using objects (phone-to-ear, briefcase-in-hand).
- Empty-panel environmental shots.

Why Tier 1: unlocks a chunk of Wood's framing vocabulary that v1 ships
without, and props are the natural next axis of comedic specificity. GYWO's
defining visual is "person holding phone" — that's a prop in a hand.

Dependencies: none architecturally, but doubles per-style template work.
Each new style would then need to render every character type *and* every
prop type.

Decision point when starting: ship props with a small initial set (5-8) or
go broader at start? Recommend small — phone, briefcase, chair, computer,
car — and grow with demand.

### Non-figure Wood framings

The remaining Wood panels that v1 deferred. Implements:

- High-angle environmental shots
- Object-only close-ups (hand on object, object alone)
- Compositional framings that need props or environment

Why Tier 1: completes the Wood vocabulary the project advertises.

Dependencies: props system. Cannot ship before props.

### MP4 slideshow output

Each panel shown for ~2 seconds (configurable), dialog appearing as the
panel appears, output as MP4 for TikTok / Instagram Reels / YouTube Shorts.

Implementation: render each panel to PNG (already supported in v1), then
use FFmpeg to assemble into video with per-panel duration and crossfade
transitions. Optional background music (user supplies path; we don't ship
audio). Optional voiceover via TTS or user-supplied audio file per panel.

Why Tier 1: the consumption-question discussion identified short-form
video as a real distribution channel. Comics in this register translate
well to slideshow video (the dialog is the content).

Dependencies: PNG output (already in v1). Adds FFmpeg as a dependency
(user must install separately; we don't bundle).

Decision point: do we support voiceover at all in v1.1, or just silent
slideshow? Recommend voiceover deferred to Tier 2 — silent slideshow with
on-screen dialog text is plenty for first cut.

---

## Tier 2 — Worth doing if v1 finds an audience

Items that meaningfully expand the tool's range but are not the next
obvious step from v1.

### Manuscript style

Medieval marginalia-inspired. Clean ink line, limited tempera palette,
parchment background, wonky proportions. The style alone is doable; what
v1 deferred was the recognition that what makes manuscript illustrations
*funny* is the iconography (knight vs snail, etc.), which can't be
procedurally generated — but the formal style is funny enough against
modern dialog to earn its place.

Dependencies: props system (a manuscript-style strip benefits enormously
from absurd props — giant snail, anatomically wrong lion, severed head,
inappropriate musical instrument). So tier 2 because props are tier 1.

### Golden Age comic style

Heavy variable line, four-color palette with benday-dot suggestion,
blocky 1:6 proportions, melodramatic register.

Dependencies: none. Just per-style template work.

### Voiceover support for MP4 slideshow

Either TTS (using a system TTS or a service) or user-supplied audio files
per panel. Captions for accessibility regardless.

Dependencies: MP4 slideshow output (Tier 1).

### Speech bubbles (as an alternative to captions)

A real upgrade over caption-style dialog. Requires:

- Bubble shape definition per style (round, rectangular, jagged for shouts).
- Tail positioning toward the speaker.
- Multi-bubble panels (back-and-forth within a panel).
- Bubble placement that doesn't cover important parts of the figure.

Why Tier 2: this is a significant feature, and v1's caption approach
actually works fine for the GYWO register. Speech bubbles matter more for
comics that *aren't* dialog-driven gag strips.

Dependencies: none.

### Web preview server with live reload

Run `comic-render --serve` and get a local server that watches the script
and cast files and re-renders on save. For iterative authoring.

Dependencies: none. Moderate implementation work.

### Empty / environmental panels

Panels with no figures, just a prop or environment shot. Distinct from
single-figure panels with `figures: []`. Wood includes these in his
22-panel sheet.

Dependencies: props system.

---

## Tier 3 — Speculative, may or may not be worth doing

Items that are interesting but not clearly wanted. Don't build until
there's specific demand.

### Manga style (probably 4-koma specifically)

4-koma is the most procedurally tractable manga form: four vertical
panels, deadpan setup-setup-twist-punchline. Other manga forms (shōnen,
shōjo, gekiga) depend on inking and layout conventions that are harder to
template.

Why Tier 3: the user explicitly wasn't sure they'd use it. Building
speculatively risks an unused style.

### Smart framing selection based on dialog content

Heuristics that pick framings based on dialog length, punctuation,
emotional tone. Long monologue → wide shot. Single exclamation → extreme
close-up. Question → over-the-shoulder. Could be a simple keyword/length
heuristic or could pull in an LLM for nuance.

Why Tier 3: the v1 random-with-avoid-repeats picker may turn out to be
good enough. Worth waiting for real-use signal that the random picker
makes bad choices often.

### Style mixing within a comic

`panel.style: pictogram` overriding the default style for one panel.
Allows juxtaposition (the boss in corporate-memphis, the employee in
pictogram). Conceptually interesting but visually challenging — the
panels won't read as part of the same world.

Why Tier 3: niche and visually risky. Might be more effective as
"chapters in different styles" than per-panel mixing.

### AI or hand-drawn figure sources

Drop-in alternative to procedural generation. User provides SVG files for
their cast, the tool uses them in place of templates. Or AI generates
figures from prompts, the tool vectorizes them.

Why Tier 3: explicitly out of scope per the design rule
("procedural-only"). Listed for completeness — if someone wants to fork
the project, this is a natural extension point.

### Kirby- and Barsotti-inspired styles

The discussion identified both as effectively un-templatable. Listed here
to remember they were considered and rejected, in case future thinking
changes the calculus.

### Per-panel layout control

Some panels twice as wide, some panels stacked. Real comic-book page
layout. Out of v1 scope and not really a strip-format feature; would only
matter if the tool ever grew to support comic-book-page output.

Why Tier 3: explicit non-goal of the daily-strip target.

---

## When to triage

Re-read this document:

- When v1 ships and you start posting strips. What did you immediately
  wish you could do?
- When you've used the tool for a few weeks. What slowed you down? What
  did you work around?
- When someone else uses the tool. What did they ask for first?

Promote items between tiers based on what those reveal. Demote items
that turn out not to matter.

---

## Things that are not on this roadmap

For clarity, things that have been considered and rejected (not deferred):

- A GUI editor. Defeats the "text-driven, version-controllable" point.
- AI-generated figures as the default path. Explicitly out of scope.
- Mimicking copyrighted characters or specific artists' styles. The
  "inspired by formal qualities only" rule is permanent.
- Server-rendered web app. Static output is the architecture.
- Full comic book page layouts. Different format target than this tool's
  scope.

If any of these turn out to be wanted, they're a different project, not a
roadmap item for this one.
