# Scene Revision And Versioning

## Purpose

Preserve previous iterations and make comparison easy. A requested scene change creates a new version; it does not overwrite the existing composition.

## Core Rule

When the user requests any change to an existing scene:

1. Keep the existing composition untouched.
2. Use the latest version as the base.
3. Create a new version immediately after the existing scene in the Remotion composition list.
4. Keep the original scene number and title.
5. Increase only the version number.
6. Render the new version to a distinct output filename.

## Display Naming

Use:

```text
Scene <number> V<version> - <original title>
```

Examples:

```text
Scene 2 - The Workflow Problem
Scene 2 V2 - The Workflow Problem
Scene 2 V3 - The Workflow Problem
```

## Composition IDs And Files

Use code-safe identifiers and filenames:

```text
Scene2WorkflowProblem
Scene2V2WorkflowProblem
Scene2V3WorkflowProblem

out/scene-02-workflow-problem.mp4
out/scene-02-v2-workflow-problem.mp4
out/scene-02-v3-workflow-problem.mp4
```

## Requests That Trigger A New Version

Treat these as revision requests:

- add an element to a scene;
- change the pacing;
- reorient a layout;
- remove the background;
- prepare chroma key;
- insert external images;
- try another visual direction;
- revise or update an existing scene.

## Final Rule

Never replace. Always version.

