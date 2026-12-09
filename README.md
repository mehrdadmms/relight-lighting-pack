# Relight Lighting Pack

38 named lighting reference images for relighting video with [Livepeer Agent](https://agent.livepeer.org).

Pick a look, hand its image to the agent together with your clip, and the agent re-renders the clip in that light.

![Looks 01 to 19](grid-1.jpg)

![Looks 20 to 38](grid-2.jpg)

## What is in here

| Path | What |
|---|---|
| `looks/` | 38 reference images, 16:9 JPEG, one per look (01–23 at 2672×1504, 24–38 at 1360×768) |
| `grid-1.jpg`, `grid-2.jpg` | Every look on two sheets, in number order (01–19 and 20–38) |
| `prompt.md` | The relight prompt, ready to paste |
| `examples/` | One worked example: a relit interview clip and the exact prompt that made it |
| `LICENSE` | MIT |

Every image shows the same AI-generated model in the same pose on a plain background, so what changes from one image to the next is the light. She is not a real person.

## How to use it with Livepeer Agent

1. Open [agent.livepeer.org](https://agent.livepeer.org) and start a new request.
2. Attach **your video clip** (up to 15 seconds per shot) and **one image from `looks/`**.
3. Paste the prompt from [`prompt.md`](prompt.md) and fill in the two bracketed lines: who is in your clip, and the look you picked.
4. Ask for **Seedance 2.5** at **720p**. Check the price the agent shows, then approve it.
5. Put your original audio back on the result if you need the voice untouched. The relight regenerates the picture, not your soundtrack.

### Run a short test first

A relight redraws every frame. It follows your clip closely, but it is a new render, so clothes, background details and small facial features can drift.

- Cut 4 seconds of your clip and run that at 480p before paying for the full length.
- Compare it with the original. Whatever changed that should not have, write it into the `[REQUIREMENTS]` block as a rule (for example: "the sweater stays a plain crewneck, no collar, no zip") and run again.
- Go to full length at 720p once the test holds.

### Tips

- **One look per clip.** Do not attach two lighting references.
- **Say the direction in the prompt.** The image carries colour, contrast and hardness well. If the side matters ("key from the window on the right"), write it in the `[STYLE]` block.
- **Keep the camera locked** in the prompt unless your clip moves.
- **Moving light** such as police lights, lightning or fire flicker cannot come from a still image. Describe it in the prompt instead.

## Example

Original on top, relight below. The 14-second clip plays here on a loop.

![Interview clip playing, original above and golden hard-light relight below](examples/interview-relight.gif)

- **Full-quality video:** [download `interview-relight.mp4`](examples/interview-relight.mp4?raw=true), silent, 1280×1440.
- **Prompt, exactly as sent:** [`examples/interview-relight-prompt.md`](examples/interview-relight-prompt.md)
- **Settings:** Seedance 2.5, 720p, 15 seconds.
- **Light:** this example was made before the pack existed, with a golden hard-light reference. The closest look in the pack is `02 Late Sun Rembrandt`.

What it shows honestly: the gestures land at the same moments as the original and the light changes completely, but it is a re-render. A knitted texture appears behind his shoulder that is not in the source clip.

The source footage is an interview recorded by Web3 Working Group ([original video](https://www.youtube.com/watch?v=qUH7IoEApz8)). It is shown here as an example only and is not covered by this repository's MIT license.

## The looks

### Hard white light

| # | Name | What it does |
|---|---|---|
| 01 | Split Noir | Hard white light from one side, the other half of the face in black |
| 03 | Top Spot | Narrow cool spotlight from above, a cone of light on the wall |
| 04 | Edge Graze | Bright white background, subject dark with light grazing the contours |
| 15 | Backlit Outline | Near silhouette with a thin white rim |
| 17 | Hard Left | Hard white key from the left |
| 18 | Direct Flash | On-camera flash, hard shadow on the wall behind |
| 19 | Bright Backlight | Blown-out background, face in open shade |
| 20 | Hard Right | Hard white key from the right |
| 33 | Stage Beam | Theatre spotlight through haze on black |
| 37 | White Underlight | Hard light from below, horror mood |

### Soft and natural

| # | Name | What it does |
|---|---|---|
| 10 | Halo Beauty | High-key white with a glow behind the head |
| 12 | Clean Studio | Neutral soft studio key on grey |
| 21 | Window Light | Soft daylight from one side |
| 22 | Overcast | Flat, even, shadowless daylight |
| 24 | Butterfly | Key above the camera, small shadow under the nose |
| 25 | Clamshell | Soft key above and fill below |
| 26 | Loop | Key slightly to one side, everyday portrait light |
| 35 | Office Fluorescent | Flat overhead light with a green cast |

### Warm

| # | Name | What it does |
|---|---|---|
| 02 | Late Sun Rembrandt | Hard golden sun from the side, deep warm shadows |
| 11 | Last Light | Warm evening sun on the whole face |
| 16 | Fireside | Low orange firelight from one side |
| 27 | Blinds | Hard sun through blinds, stripes of shadow |
| 28 | Dappled Leaves | Sun through foliage, scattered patches |
| 29 | Lamp Glow | Warm lamp light in a dim room |
| 30 | Candlelight | Small pool of warm light, darkness around |
| 34 | Streetlight | Orange sodium light from above at night |

### Cool and night

| # | Name | What it does |
|---|---|---|
| 13 | Night Blue | Dim cool moonlight |
| 23 | Blue Hour | Blue dusk with a trace of warm |
| 31 | Screen Glow | Cold monitor light on the face in a dark room |

### Colour

| # | Name | What it does |
|---|---|---|
| 05 | Ember and Ocean | Orange key on the skin, blue everywhere else |
| 06 | Crossfire Red Teal | Hard red from one side, cyan from the other |
| 07 | Midnight Ember | Deep blue night with a thin amber edge |
| 08 | Floor Glow | Amber light from below, blue rim above |
| 09 | Twin Neon Edges | Dark face, magenta and cyan edges from behind |
| 14 | Pink Lime Split | Pink on one half of the face, green on the other |
| 32 | Teal and Orange | Orange skin, teal shadows and background |
| 36 | Neon Rain | Wet night, pink and cyan signage glow |
| 38 | Colour Silhouette | Black profile against a saturated backdrop |

## How the pack was made

All 38 images were generated with Livepeer Agent from one master image of the model and a written description of each light. Looks 01–23 were generated from the master as a reference, so her framing shifts slightly between them. Looks 24–38 are relights of the master itself, so her outline stays fixed. Nothing here is a photograph.

## License

MIT. See [`LICENSE`](LICENSE). Use the images and the prompt in your own work, commercial or not.

The MIT license covers the images in `looks/`, the grids and the prompts. It does not cover the source footage in `examples/interview-relight.mp4` and `examples/interview-relight.gif`, which belongs to its original publisher.
