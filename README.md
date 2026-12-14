# Awesome Seedance: Prompt Guide & How-To

A practical guide to writing prompts for **Seedance 2.5** and **Seedance 2.0** AI video models: copy-paste prompt templates, image-to-video tips, start + end frame, multi-reference with `@Image1`, and continuing a video from its last frame.

- **Try the prompts in your browser**: [Seedance 3.0 Studio (`seeddance3.org`)](https://seeddance3.org/)
- **Full prompt guide with video examples**: [seeddance3.org/prompts](https://seeddance3.org/prompts)
- **Community showcase with credited prompts**: [seeddance3.org/showcases](https://seeddance3.org/showcases)

> **Unofficial guide.** Seedance 3.0 Studio is an independent AI workspace. It is not affiliated with or endorsed by ByteDance or any model vendor named here. Model names belong to their owners.

![Cinematic Seedance prompt example](https://seeddance3.org/imgs/seedance3/prompts/seedance-3-cinematic-prompt-example.png)

---

## Contents

- [Which Seedance models can I use?](#which-seedance-models-can-i-use)
- [The prompt formula](#the-prompt-formula)
- [Copy-paste prompt templates](#copy-paste-prompt-templates)
- [Image-to-video: describe motion, not the picture](#image-to-video-describe-motion-not-the-picture)
- [Start + end frame](#start--end-frame)
- [Multi-reference with @Image1, @Video1, @Audio1](#multi-reference-with-image1-video1-audio1)
- [Making longer stories: continue from the last frame](#making-longer-stories-continue-from-the-last-frame)
- [Common mistakes](#common-mistakes)
- [FAQ](#faq)
- [License](#license)

---

## Which Seedance models can I use?

These are the Seedance models available in [Seedance 3.0 Studio](https://seeddance3.org/) as of December 2026.

| Model | Length | Resolution | Max references (image / video / audio) | Video Edit & Extend |
| :--- | :--- | :--- | :--- | :--- |
| **Seedance 2.5** | 4–30s | 480p, 720p, 1080p, 4K | 30 / 10 / 10 | Yes |
| **Seedance 2.5 Flash** | 4–30s | 480p, 720p | 10 / 5 / 5 | Yes |
| **Seedance 2.0** | 4–15s | 480p, 720p, 1080p, 4K | 9 / 3 / 3 | No |
| **Seedance 2.0 Fast** | 4–15s | 480p, 720p | 9 / 3 / 3 | No |
| **Seedance 2.0 Mini** | 4–15s | 480p, 720p | 9 / 3 / 3 | No |

- **Aspect ratios**: adaptive, 16:9, 9:16, 1:1, 4:3, 3:4, 21:9.
- **Sound**: native audio is on by default.
- **Prompt length**: up to 10,000 characters.
- **Seedance 3** itself is not released yet. Seedance 2.6 and Seedance 3 Pro show as "Coming soon" in the studio.

Plans and credit prices: [seeddance3.org/pricing](https://seeddance3.org/pricing).

## The prompt formula

**[Subject] + [Action] + [Environment] + [Lighting / Atmosphere] + [Camera Movement] + [Style]**

```text
A black cat [subject] leaping gracefully from one rooftop to another [action] across a twilight cityscape with distant twinkling lights [environment], warm amber streetlights creating long shadows [lighting], smooth tracking shot following the jump in slow motion [camera], Studio Ghibli animation style [style]
```

![Prompt input in the studio](https://seeddance3.org/imgs/seedance3/prompts/seedance-3-prompt-input-interface.png)

## Copy-paste prompt templates

### Cinematic

```text
A lone figure standing on the edge of a cliff overlooking a vast misty valley at golden hour. Volumetric sunlight streaming through clouds, lens flare, warm color grading. Slow dolly forward with subtle parallax, cinematic 2.39:1 aspect ratio
```

### Nature & landscape

```text
Snow-capped mountain peaks reflected in a crystal-clear alpine lake at sunrise. Morning mist rising gently from the water surface, wildflowers swaying in a light breeze in the foreground. Slow aerial drone shot pulling back to reveal the full panorama, photorealistic
```

### Product & commercial

```text
A pair of sleek black wireless headphones floating and slowly rotating above a reflective dark surface. Subtle smoke effects drifting beneath, gradient background from deep navy to black. Professional studio lighting with soft rim light, 360-degree orbiting camera
```

```text
A frosted glass perfume bottle on a bed of white silk, soft directional light creating elegant shadows. Rose petals falling in slow motion around the bottle. Smooth 360-degree orbit, luxury fashion video advertisement aesthetic
```

![Product prompt example](https://seeddance3.org/imgs/seedance3/prompts/seedance-3-product-prompt-example.png)

### Sci-fi & fantasy

```text
A vast alien desert planet with two suns setting on the horizon, casting long purple and orange shadows across sand dunes. A lone spacecraft descending with landing thrusters firing, kicking up dust clouds. Wide establishing shot, epic sci-fi scale
```

### Urban & street

```text
A person with a backpack walking through a trendy neighborhood street lined with vintage cafes and colorful street art murals. Late afternoon golden hour light casting long shadows, shallow depth of field with bokeh highlights. Tracking shot following from behind, indie film aesthetic
```

More templates with finished videos: [seeddance3.org/prompts](https://seeddance3.org/prompts).

## Image-to-video: describe motion, not the picture

The model already sees your image. Use the prompt for **what moves and how the camera behaves**.

```text
The woman turns her head slowly to the left, her hair flowing with the movement. A gentle breeze moves through the scene. Soft bokeh background shifts with subtle parallax. Slow motion, cinematic
```

1. Describe motion, not appearance.
2. Keep movement natural; small, believable motion works better than big transformations.
3. Say whether the camera is static or moving.
4. Match the mood of the image.
5. Use a sharp JPG or PNG, ideally 720p or larger.

![Image-to-video in the studio](https://seeddance3.org/imgs/seedance3/prompts/seedance-3-image-to-video-interface.png)

## Start + end frame

In **Image to Video**, choose **Start + end** and upload two images. The first is the opening frame, the second is the closing frame; the prompt describes the move between them.

```text
Smooth camera push-in from the wide street shot to the close-up of the shop sign, morning light growing warmer, pedestrians passing naturally
```

## Multi-reference with @Image1, @Video1, @Audio1

In **Multi Reference** mode, upload images, videos or audio, then type `@` in the prompt to point at them: `@Image1`, `@Video1`, `@Audio1`. Numbers count separately for each type.

```text
@Image1 is the main character. She walks through the market from @Image2, wearing the jacket from @Image3. Handheld camera following at shoulder height, matching the pace of @Video1
```

- Seedance 2.5 accepts up to 30 images, 10 videos and 10 audio clips.
- Seedance 2.0 models accept up to 9 images, 3 videos and 3 audio clips.
- You need at least one image or video; audio-only references work on Seedance 2.5 and 2.5 Flash.

![Multimodal input](https://seeddance3.org/imgs/seedance3/seedance-3-ai-multimodal-input.png)

## Making longer stories: continue from the last frame

1. Generate your first clip.
2. Turn on **Return Last Frame**, or use **Continue this video**, so the last frame becomes the first frame of the next clip.
3. Write the next prompt for what happens next, and repeat.

On Seedance 2.5 you can also use **Video Extend** to add seconds to an existing clip, or **Video Edit** to restyle it while keeping its motion.

## Common mistakes

- **Too vague**: "A cool video of space" gives the model almost nothing. Name objects, colors and camera movement.
- **Contradictions**: "A bright sunny scene at midnight" confuses the model.
- **Keyword stuffing**: repeating "4K ultra HD masterpiece" does not help. Describe the scene instead.
- **No camera direction**: add at least one camera instruction (dolly, pan, tracking, aerial, close-up…).
- **Too many scenes in one prompt**: one prompt = one scene. For several scenes, generate clips and continue from the last frame.

## FAQ

**How long should a prompt be?**
Usually 30–150 words. A clear 50-word prompt beats a rambling 200-word one.

**English or another language?**
English prompts tend to be followed most closely; other languages also work.

**Is there a negative prompt?**
No separate field. Describe what you want ("sharp focus, crisp detail") instead of what you don't.

**Can I reuse a text-to-video prompt for image-to-video?**
Better not. Text-to-video prompts describe the whole scene; image-to-video prompts should describe only motion.

**Where can I see real results with their prompts?**
[seeddance3.org/showcases](https://seeddance3.org/showcases): community videos shown with credit to their creators.

## License

Text in this repository: [CC0 1.0](LICENSE). Images are hosted on seeddance3.org and are not covered by this license.
