# AI Video Template Engine

A Python CLI prototype for turning edited reference videos into reusable, CapCut-style video templates.

The long-term goal is an AI editing app where a user can provide a reference video style, let an agent analyze the editing structure, and then reuse that style with new raw footage. The prototype focuses on the engine layer: style inspection, motion analysis, template extraction, replaceable video slots, text layers, audio layers, and FFmpeg-based rendering.

## Why This Project Exists

Short-form editing templates are powerful because they separate a repeatable editing pattern from the user's own media. This project explores how to make that separation programmable:

- analyze a reference edit
- identify timing, opening effects, text overlays, transitions, and audio
- save the result as structured JSON
- replace template slots with new videos in a deterministic render pipeline

## Current Features

- CLI workflow for learning a video style from a reference video
- OpenAI-powered reference-frame analysis for visual style notes
- FFmpeg/ffprobe inspection for duration, aspect ratio, codecs, and audio presence
- Scene-cut and motion sampling utilities for effect analysis
- Structured template extraction with reusable slots, text layers, audio layers, and effect recipes
- Ordered asset manifests for replacing template media
- Rendering pipeline that combines replacement videos, template text, and optional reference audio

## Example Workflow

```bash
cp .env.example .env
# Add your own OPENAI_API_KEY to .env

python3 -m ai_video_editor.cli inspect \
  --name demo-inspection \
  --reference path/to/reference.mp4

python3 -m ai_video_editor.cli motion-inspect \
  --name demo-opening-motion \
  --reference path/to/reference.mp4 \
  --start 0 \
  --end 3 \
  --step 0.2

python3 -m ai_video_editor.cli extract-template \
  --name demo-vlog-template \
  --reference path/to/reference.mp4 \
  --inspection-report reports/demo-inspection.json \
  --motion-report reports/demo-opening-motion.json \
  --recipe recipes/demo-opening-motion.json

python3 -m ai_video_editor.cli assets-manifest \
  --name demo-assets \
  --assets-dir path/to/replacement-assets

python3 -m ai_video_editor.cli render-structured-template \
  --template templates/demo-vlog-template/template.json \
  --manifest manifests/demo-assets.json \
  --output exports/demo-output.mp4
```

## Template Model

The public examples use placeholder file paths only. Real videos, extracted audio, and private analysis reports are intentionally excluded from this repository.

```text
reference video
  -> inspection report
  -> motion report
  -> effect recipe
  -> structured template.json
  -> replacement asset manifest
  -> rendered output video
```

See [examples/template.json](examples/template.json) and [examples/manifest.json](examples/manifest.json) for the current schema direction.

## Architecture Notes

- `ai_video_editor/cli.py` defines the product-facing commands.
- `ai_video_editor/core.py` contains FFmpeg orchestration, template extraction, asset manifests, and rendering.
- `ai_video_editor/providers/openai_provider.py` handles multimodal style analysis through the OpenAI API.
- `docs/ARCHITECTURE.md` explains the pipeline and current design decisions.
- `docs/PRIVACY.md` explains what is excluded from the public repo.

## Status

This is an MVP and portfolio project, not a finished consumer editing app yet. The current milestone is a reliable template engine before building a polished UI. The hardest open problem is precise reconstruction of complex editor-native effects, such as angled gallery slides, animated stickers, and layered text presets.

## Roadmap

- Improve visual effect detection for opening slides and transition timing
- Add richer text-layer extraction and editable text overrides
- Add template slot mapping UI
- Add local preview generation for each template component
- Store reusable templates in a searchable style library
- Build a simple web interface after the engine workflow is stable

## Tech Stack

- Python
- FFmpeg and ffprobe
- Pillow
- OpenAI API
- JSON template schemas

## Privacy

This public repository is a sanitized showcase version. It does not include private `.env` files, API keys, personal videos, extracted template audio, or local machine paths.
