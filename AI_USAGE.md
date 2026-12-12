# AI usage disclosure

This is a project-level disclosure of the AI tools used in Mars BEACON. It does not claim that every file was AI-generated, and it is not a verified per-file authorship map.

## Tools

| Tool | Role | Scope |
|---|---|---|
| Anthropic Claude Code | AI coding assistant | Project-level development (frontend, backend, pipeline). Per-file allocation not recorded. |
| OpenAI Codex | AI coding assistant | Project-level development, training and reconstruction assistance (`docs/training/`, `pipeline/codex/`), README and submission documentation. |
| Microsoft [TRELLIS.2](https://github.com/microsoft/TRELLIS.2) | 3D concept-model generation | The GLB collection in `fixtures/models/`. |
| ChatGPT image generation | Concept illustration and explanatory diagrams | `assets/visuals/`. See [assets/visuals/AI_ATTRIBUTION_AND_USAGE.md](assets/visuals/AI_ATTRIBUTION_AND_USAGE.md). |

Machine-readable metadata: [assets/AI_METADATA.json](assets/AI_METADATA.json).

## Generated assets

- `fixtures/models/astronaut_elena.glb`
- `fixtures/models/astronaut_tomas.glb`
- `fixtures/models/habitat.glb`
- `fixtures/models/rover.glb`

These are **concept assets**, distinct from the NASA observational terrain and rover imagery used elsewhere in the project. Per-file generation mapping and input rights are still to be confirmed (see [assets/ASSET_CREDITS.csv](assets/ASSET_CREDITS.csv)).

The procedural habitat, rover and crew geometry in `frontend/src/render/Assets.tsx` is code-generated, not part of the TRELLIS.2 collection.

## Visible labelling rule

Before publishing screenshots or video that show the generated 3D assets, add a visible label:

> **AI-generated 3D assets using Microsoft TRELLIS.2**

Keep it visible throughout any generated video portions. An acknowledgement in the README does not replace this label.

## What is *not* AI-generated

Orbital terrain, orthoimagery and rover frames come from NASA/JPL/USGS products (see [REFERENCES.md](REFERENCES.md)). Model predictions (M1 segmentation overlays, M2 boulder detections) are derived outputs and are labelled as predictions, not observations.
