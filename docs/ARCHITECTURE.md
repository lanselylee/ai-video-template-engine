# Architecture

The project is structured around a template-engine workflow rather than a traditional timeline editor.

## Pipeline

1. Reference inspection
   - Probe video metadata with ffprobe.
   - Sample frames for AI analysis.
   - Detect scene cuts and visual rhythm.

2. Motion analysis
   - Sample dense frame ranges for effects such as opening slides, tilts, zooms, and transitions.
   - Save observations as JSON reports.

3. Recipe generation
   - Convert motion observations into a lower-level effect recipe.
   - Recipes are intentionally explicit so they can be inspected and improved.

4. Template extraction
   - Build `template.json` with replaceable slots, text layers, audio layers, and recipe references.
   - Extract reference audio into the template directory when available.

5. Replacement rendering
   - Scan ordered replacement assets into a manifest.
   - Render slot videos in sequence.
   - Apply template text layers with Pillow when requested.
   - Mux template audio back into the final output when requested.

## Design Principles

- Keep the engine deterministic once a template is extracted.
- Store learned editing structure in JSON so it can be reviewed, versioned, and improved.
- Treat videos and extracted audio as private runtime data.
- Build the CLI first, then add UI once the template model is stable.

## Current Limitations

- Text and sticker extraction is not yet as precise as editor-native template files.
- Complex transitions are represented approximately.
- The renderer currently prioritizes proof of concept over perfect visual parity.
- The system does not yet include a persistent template library database.
