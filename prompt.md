# Relight prompt

Attach your video and one image from `looks/`, then paste this. Replace the two bracketed parts.

```
[ASSETS]
@Video1: SOURCE FOOTAGE, the thing to keep. [Describe your subject, their clothes and the room in one or two lines.] Face, identity, expression, lip movement, motion, clothes, the room, the framing and the timing are the ground truth.
@Image1: LIGHTING REFERENCE ONLY. [Name of the look, and one line on what the light does, copied from the README.] Take only the light, colour and contrast from @Image1. Do not take its person, hair, clothes, pose or setting.

[SUMMARY]
Relight @Video1 with the lighting of @Image1. The same person says the same words with the same motion in the same room, frame for frame. Only the light changes.

[STYLE]
Same camera, lens, framing and distance as @Video1, locked off, no camera movement. Light direction, hardness, colour and contrast matched to @Image1. Photoreal, natural skin texture.

[PLOT]
Exactly the action of @Video1 from its first frame to its last, in the same order and at the same moments. The light stays the same from the first frame to the last.

[REQUIREMENTS]
- This is a relight, not a new scene. Keep every frame of @Video1 aligned in time.
- The face, hair and clothes are identical to @Video1 in every frame.
- The room and every object keep the shape and position they have in @Video1. Nothing added, nothing removed.
- Light direction, colour and contrast stay constant: no flicker, no drifting shadows.
- Do not copy the person, hair, clothing or pose from @Image1.
- No camera movement, no zoom, no cuts. No new text or logos. No music and no new sound.
```

Settings: Seedance 2.5, 720p, the same length as your clip (15 seconds at most per shot), aspect ratio matching your clip.

After a test run, add one line to `[REQUIREMENTS]` for each thing that drifted.
