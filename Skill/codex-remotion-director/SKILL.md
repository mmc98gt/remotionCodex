---
name: codex-remotion-director
description: "Direct Remotion motion-graphics projects from scripts: draft scene plans, choose creative directions, build React compositions, create non-destructive scene revisions, place media assets, preview representative frames, and render versioned outputs. Use when Codex needs to turn a script into Remotion scenes, revise existing motion graphics, prepare webcam layouts or chroma-key variants, add images to scenes, or render scene batches."
---

# Codex Remotion Director

Use the installed Remotion best-practices skill alongside this skill when available. Load its topic-specific rule files only when needed.

## Start

1. Inspect the existing Remotion project before editing.
2. Read project-level `AGENTS.md` instructions when present.
3. Before drafting or building scenes, read the four creative rules under `Resources/` when present.
4. Read [references/project-layout.md](references/project-layout.md) before creating folders, adding media, or rendering.
5. Read [references/scene-workflow.md](references/scene-workflow.md) before planning batches, revising scenes, preparing chroma-key output, or inserting images.

## Work Efficiently

- Use targeted reads and searches to understand existing compositions.
- Keep progress updates concise.
- Edit only the files needed for the requested scene batch or revision.
- Reuse established project helpers and visual primitives.
- Prefer representative still renders before full batch renders.
- Use the Browser plugin to inspect the local Studio URL after significant visual changes when it is available.

## Preserve Revisions

Never overwrite an existing scene composition when the user requests a change. Create the next version from the latest version, register it as a separate composition, and render it to a distinct filename.

## Verify

For meaningful implementation changes:

1. Run the project's available typecheck or build command when present.
2. Render at least one representative still.
3. Inspect the result visually when possible.
4. Report the files changed and the verification performed.
