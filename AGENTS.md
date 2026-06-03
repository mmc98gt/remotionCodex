# Codex Remotion Project Rules

## Scope

Apply these instructions when drafting, implementing, revising, previewing, or rendering Remotion motion-graphics scenes in this project.

## Required Context

Before drafting or building scenes, read:

- `Resources/01-text-style.md`
- `Resources/02-scene-composition.md`
- `Resources/03-scene-revision-versioning.md`
- `Resources/04-creative-unlock.md`

Do not load `Resources/revision-prompts.md` unless the user asks for a layout revision, chroma-key export, or image-placement revision. It is a prompt library, not a permanent style rule.

## Working Rules

1. Translate script meaning into visuals. Do not create animated subtitles by default.
2. Use minimal text. Prefer short labels, UI tags, counters, diagrams, icons, and visual metaphors.
3. State the chosen creative direction before building each requested batch of scenes.
4. Preserve existing scene compositions. Create a versioned composition for every revision.
5. Use the latest scene version as the base for the next revision.
6. Store imported media under `public/assets/` and load it with `staticFile()`.
7. Keep generated videos and stills under `out/`.
8. Use frame-driven Remotion animation primitives. Keep animation deterministic.
9. For meaningful visual changes, render at least one representative still before reporting completion.
10. When a local Studio URL is known and the Browser plugin is available, open it after significant visual changes.

## Naming

- Composition ID: `Scene<N><OptionalVersion><PascalCaseTitle>`.
- Display label: `Scene <N> [V<version>] - <Title>`.
- Rendered file: `scene-<NN>[-v<version>]-<kebab-title>.mp4`.

Examples:

```text
Scene13AttentionReset
Scene13V2AttentionReset
scene-13-attention-reset.mp4
scene-13-v2-attention-reset.mp4
```

## Project Layout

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

