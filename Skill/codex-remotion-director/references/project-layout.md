# Remotion Project Layout

## Recommended Structure

```text
project-root/
|-- AGENTS.md
|-- Resources/
|-- inputs/
|   `-- script.md
|-- public/
|   `-- assets/
|       |-- fonts/
|       |-- images/
|       |-- audio/
|       `-- video/
|-- src/
`-- out/
```

## Asset Paths

Store browser-loadable media under `public/assets/`.

```tsx
import {staticFile} from 'remotion';

const thumbnail = staticFile('assets/images/thumbnail-01.png');
```

Use:

- `public/assets/fonts/` for font files;
- `public/assets/images/` for thumbnails, screenshots, and product images;
- `public/assets/audio/` for sound effects, music, and voiceover;
- `public/assets/video/` for source footage.

Do not place reusable source media in `out/`. Reserve `out/` for generated stills and videos.

## Composition And Output Names

```text
Scene13AttentionReset
Scene13V2AttentionReset

out/scene-13-attention-reset.mp4
out/scene-13-v2-attention-reset.mp4
```

## Commands

Start Studio:

```powershell
npx remotion studio
```

Render a representative still:

```powershell
npx remotion still <composition-id> out/preview.png --frame=30 --scale=0.25
```

Render a composition:

```powershell
npx remotion render <composition-id> out/scene-01-title.mp4
```

The `<Composition>` width and height define output resolution. Confirm orientation and resolution before batch rendering.

