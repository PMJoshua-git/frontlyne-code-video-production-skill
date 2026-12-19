# Technical Stack and Rendering

## Recommended default

For a repeatable code-based animation system, use:

- **Remotion + React + TypeScript** for frame-based composition, scene sequencing and reusable video components.
- **SVG and CSS** for crisp vector illustrations, diagrams, labels, charts and UI-like visuals.
- **Python** for supporting data preparation, batch asset generation, image processing or automation when it is genuinely useful.
- **FFmpeg** for final encoding, audio processing, resizing, stream inspection, subtitle operations and delivery conversions.

This is a default recommendation, not a rule to rewrite a working project. If a project already uses Python, Pillow, SVG and FFmpeg effectively, continue with it unless a clear limitation justifies changing the stack.

## Why this stack

Remotion offers a compositional model suited to reusable, frame-based React scenes. SVG remains sharp at different resolutions. Python is valuable for data and asset tasks. FFmpeg is a reliable finishing and media-processing tool. Use each tool for the job it does well rather than forcing all stages into one library.

## Tool selection

| Need | Preferred approach |
|---|---|
| Animated text, cards, charts and diagrams | Remotion/React or SVG/CSS scene rendered to video |
| Reusable scene timeline | Remotion compositions and sequences |
| Custom vector illustration | SVG; optionally animate with React/CSS |
| Data calculations and batch asset work | Python |
| Character rig/poses | Approved vector/2D assets and reusable pose components |
| Screen-like UI demo | Actual product capture or accurate, clearly illustrative mock UI |
| Audio mixing/normalisation | FFmpeg plus listening checks |
| Final encoding and resize | FFmpeg |
| Complex mathematical diagrams | SVG or a specialist tool when necessary |

## Rendering standards

- Primary social master: 1080×1920, 9:16, 30 fps, H.264 MP4, AAC audio as a broadly compatible starting point.
- YouTube long-form landscape, if needed: 1920×1080, 16:9, 30 fps.
- Do not treat every platform's requirements as permanent. Verify current upload specs at publish time.
- Keep a clean high-quality master and create distribution copies from it.
- Use a constant frame rate for broadly compatible social delivery unless a platform or workflow requires otherwise.
- Avoid unnecessary repeated lossy exports. Keep intermediate masters high quality.

## Project engineering

- Keep each scene in its own component or module.
- Store copy, timing, chart data and labels as structured data where practical.
- Use central design tokens for colours, font choices, spacing and recurring motion values.
- Use frame-based timing rather than arbitrary wall-clock timers.
- Make random-looking animation deterministic by seeding randomness.
- Preload and verify all media assets.
- Use lazy loading or sensible asset organisation if the project becomes large.
- Avoid giant single-file scripts and duplicated animation logic.

## Efficient rendering

1. Render a single scene or short excerpt first.
2. Review at low resolution or draft quality.
3. Confirm text, layout, timing and audio.
4. Render the full master only after the rough cut is approved.
5. Use hardware acceleration when available and verified; retain a reliable fallback.
6. Monitor output dimensions, frame rate, audio stream and file integrity.

## FFmpeg finishing checklist

- Inspect source and output streams with `ffprobe`.
- Confirm scale and aspect ratio; avoid accidental stretching.
- Confirm audio sample rate/channels and no clipping.
- Apply measured loudness processing only after checking the mix.
- Ensure subtitle timing and font rendering are correct.
- Use a suitable H.264 profile/preset and bitrate or CRF for the destination.
- Check the final file by playing it from beginning to end.

## Avoid

- Choosing Manim, MoviePy, Blender, Remotion or another tool by habit without matching it to the job.
- Rendering all scenes repeatedly at full resolution during development.
- Baking data and copy directly into animation code when they should be editable inputs.
- Using unsupported or unlicensed fonts and media.
- Treating code completion as proof that the rendered file is correct.
