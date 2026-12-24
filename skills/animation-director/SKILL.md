---
name: animation-director
description: Write a shot-by-shot direction sheet for short animated or generated video before building it. Use when planning movement, camera, light, and sound for a short-form video, explainer, or reference remake with original story and assets.
---

# Animation Director

Produce a direction sheet before generation or code. The sheet is the contract the builder renders against and the reviewer checks frames against.

## Inputs

- Goal, platform, duration, aspect ratio, and audience action.
- Reference analysis if one exists: hook timing, shot lengths, camera moves, caption style, sound cues. Use format evidence only. Story, characters, script, and assets stay original.
- Available renderer and generation route, with their real limits.

## Direction sheet, one row per shot

For each shot record:

1. Time range and purpose. The first shot must carry the hook inside 3 seconds.
2. Subject and action. One clear action per shot. Name who or what moves, from where, to where.
3. Movement: entrance, exit, easing, speed change, hold frames, and what stays still so motion reads.
4. Camera: framing, angle, move (push, pan, track, orbit, shake, locked), and cut or transition into the next shot.
5. Light and color: key light direction, contrast, palette, shadow behavior, and any glow or bloom.
6. Sound: voice line, music beat, sound effect, silence beat, and caption text with timing.
7. Build note: generated clip, code-drawn scene, or still with motion. Note the fallback if generation fails.

## 3D scene checklist

When a shot is 3D or code-drawn, specify only what the shot needs:

- Geometry: procedural modeling, noise displacement, instanced foliage or crowds.
- Materials: PBR settings, emissive surfaces, water or glass shaders.
- Light: shadow mapping, volumetric light, rim light, bloom and color grade.
- Atmosphere: particles, fog, depth of field.
- Performance: target frame rate and render resolution on the actual host machine.

## Style direction

Name the style in plain terms the builder can execute, for example flat vector, paper cutout, clay look, pixel art, ink sketch, neon 3D, or minimal diagram. State line weight, palette, background detail level, and caption typography. Do not copy another creator's characters, signature compositions, or gated prompt text.

## Checks before handoff

- Hook lands in the first 3 seconds with no setup names or exposition.
- Every shot has motion or a deliberate hold. No slideshow stretches.
- Captions are large, bold, and readable at phone size.
- Audio cues line up with cuts and reveals.
- Total duration matches the target within 1 second.
- Each shot is buildable with the chosen route. Flag any shot that needs a paid generation service before spending.
