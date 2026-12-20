# Engineering 3D Video Studio

A browser-based cinematic engineering explainer short workflow built with Three.js.

## Included
- `engineering-3d-v2.skill.md`: user's full spec and template instructions for scene-by-scene engineering visuals, camera animation, timing and audio-sync expectations.
- `examples/goosebumps_3d_explainer.html`: existing Three.js explainer sample / starter reference.
- Goal: produce realistic, topic-specific 3D engineering animations with narration-matched scene actions, preview, audio import, and export.

## Workflow
1. Start from the provided template and keep the fixed player/export engine intact.
2. Replace the editable script and world/scene block with engineering-topic-specific assets built from Three.js primitives.
3. Match every narration line with a distinct visible action; use the audio duration as the timing reference.
4. Preview and validate the complete HTML in a modern browser before sharing/exporting.

## Notes
- The HTML template imports Three.js and MP4 muxer from CDN, so browser use requires internet access.
- Phone export may be demanding; keep the tab active and screen awake during rendering.
- Treat the sample as a visual/code reference, not a guarantee that every new scene has been tested.

## License
Personal project. Check upstream library licenses and any asset licensing before public reuse.
