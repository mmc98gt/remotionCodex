# Revision Prompt Library

This file is for manual use when a scene needs a specific revision. It is intentionally excluded from the permanent project context.

## Recompose For Webcam Space

```text
For Scene <N>, create the next version. Redesign the motion graphics to occupy only the <left 35% | right 35% | top 50% | bottom 50%> of the screen. Leave the opposite area completely empty for webcam placement. Do not merely scale the scene down: recompose and restructure it so the result remains clean, balanced, and intentional inside the target zone. Preserve the previous scene version.
```

## Prepare A Green-Screen Version

```text
For Scene <N>, create the next version with a perfectly flat solid chroma-green background: #00FF00. Do not use gradients, shadows, texture, fog, glow, vignette, or lighting variation on the background. Do not use green anywhere in the foreground motion graphics, UI, text, icons, or design elements.

Keep foreground panels, cards, graphics, and overlays fully solid and opaque. They may retain gradients or a glass-inspired visual treatment, but they must not be transparent or semi-transparent. Use strong contrast, clean edges, and enough visual weight for reliable removal with the DaVinci Resolve 3D Keyer. Preserve the previous scene version.
```

## Insert External Images

Place images under:

```text
public/assets/images/
```

Then use:

```text
For Scene <N>, create the next version. Replace the text placeholders inside the <phone | card | thumbnail block | other element> with one image per slide. Load images from public/assets/images/ using staticFile(). Keep aspect ratios intentional and preserve the previous scene version.
```

