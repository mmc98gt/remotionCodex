# Scene Workflow

## Plan From A Script

Translate script meaning into visual explanations. Do not default to animated subtitles.

For each scene, capture:

| Field | Purpose |
| --- | --- |
| Number and title | Stable identity |
| Script fragment | Voiceover anchor |
| Visual objective | What the viewer should understand |
| Metaphor or UI system | Main visual device |
| Minimal text | Usually one to four words |
| Approximate duration | Timing target |
| Entry and exit | Transition concept |

## Build In Batches

Default to batches of five scenes. Before implementing a batch, state:

```text
Creative direction locked: <name>.
Think <brief visual description>.
```

Rotate direction between batches when variety helps the piece. Keep one direction when continuity matters more.

## Revise Non-Destructively

Every requested modification creates the next version:

```text
Scene 13 - Attention Reset
Scene 13 V2 - Attention Reset
Scene 13 V3 - Attention Reset
```

Use the latest version as the next base. Preserve previous compositions and output files.

## Leave Space For Webcam

Recompose the graphics for the requested region, such as `left 35%`, `right 35%`, `top 50%`, or `bottom 50%`. Do not merely scale down the original layout. Keep the opposite region empty.

## Prepare Chroma-Key Output

Create a new version with:

- a flat `#00FF00` background;
- no gradients, fog, texture, shadows, glow, vignette, or lighting variation on the background;
- no green foreground elements;
- opaque, high-contrast foreground graphics;
- clean edges suitable for keying.

## Insert Images

Store images under `public/assets/images/` and load them with `staticFile()`. Replace placeholders intentionally and preserve aspect ratios.

## Verify

Before full rendering:

1. render a representative still;
2. inspect layout, text, contrast, and empty regions;
3. inspect Studio playback for timing-sensitive work;
4. render each composition to a unique file in `out/`.

