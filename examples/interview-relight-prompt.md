# Example prompt: interview relight

This is the prompt that produced [`interview-relight.mp4`](interview-relight.mp4), as it was sent.

- Model: Seedance 2.5, 720p, 16:9, 15 seconds, no generated audio
- `@Video1`: the original 14-second interview clip
- `@Image1`: a golden hard-light reference image

```
[ASSETS]
@Video1 — SOURCE FOOTAGE, the thing to keep: a man in a plain dark charcoal crewneck sweater with a white wireless earbud, seated, talking to a webcam in a white attic room. Behind him: a sloped white ceiling, a tall white-framed double-hung window with a grid of small panes on the right, a fiddle-leaf plant and a blue armchair on the left, a wooden floor, and a small round logo in the bottom right corner. His face, identity, expression, lip movement, head and hand motion, clothes, the room, the framing and the timing are the ground truth.
@Image1 — LIGHTING REFERENCE ONLY: low golden-hour sun used as one hard key light from the side. Warm amber-gold highlights, deep warm shadows with crisp hard edges, a bright patch of gold light and a hard shadow line on the wall behind, strong contrast, glossy skin highlights, rich saturated warm grade. Take only the light, colour and contrast from @Image1. Do not take its person, hair, clothes, pose or setting.

[SUMMARY]
Relight @Video1 with the lighting of @Image1. The same man says the same words with the same motion in the same room, frame for frame. Only the light changes: late golden-hour sun rakes in hard from the window side and shapes his face in Rembrandt light.

[STYLE]
Same camera, lens, framing and distance as @Video1, locked off, no camera movement. Lighting: one hard low sun key from camera right at about 45 degrees and slightly above eye level, Rembrandt pattern on the face with a small triangle of light on the shadow-side cheek, shadow side falling to deep warm brown, no fill light. Golden amber key, warm shadows, hard-edged window-pane shadow shapes thrown across the wall and ceiling behind him, the window glowing warm gold instead of white. Photoreal, natural skin texture, cinematic contrast, colour grade matched to @Image1.

[PLOT]
0–15s: Exactly the action of @Video1 from its first frame to its last, in the same order and at the same moments: the man talks to camera with the same mouth shapes, the same head movement, the same wide arm gesture and the same hand gestures, then holds still on the final frame exactly as @Video1 does. The golden hard light stays the same from the first frame to the last.

[REQUIREMENTS]
- This is a relight, not a new scene. Keep every frame of @Video1 aligned in time: same motion, same lip movement, same duration, no added or removed action.
- The man's face, age, hairline, hair and white earbud are identical to @Video1 in every frame. Do not beautify, restyle or replace him.
- His sweater stays the plain dark crewneck of @Video1: round neck, no collar, no zip, no buttons, no shirt showing underneath. It only picks up the warm light.
- The window keeps the exact shape, position, size and pane grid it has in @Video1. Do not redesign it or add windows.
- The sloped ceiling, walls, plant, blue armchair and floor keep the shape and position they have in @Video1. Nothing added, nothing removed, no new furniture or lamps.
- The small round logo in the bottom right corner stays where it is in @Video1.
- Light direction, colour and contrast stay constant for the whole take: no flicker, no drifting shadows, no change of time of day.
- Do not copy the person, hair, clothing or pose from @Image1. It is a lighting reference only.
- No camera movement, no zoom, no cuts.
- No new text, captions or logos.
- No music and no new sound.
```

## What the requirements were fixing

A 4-second test ran first, with a shorter requirements list. Three things drifted, and each became a rule above:

- the plain crewneck turned into a quarter-zip with a collar
- the window was redrawn in a different shape
- the corner logo disappeared

In the full run those three held. One new drift appeared: a knitted texture behind his shoulder that is not in the original.
