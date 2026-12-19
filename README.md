# NF Prompts

A female prompt generator for [Tensor.Art](https://tensor.art). Type a simple idea ("redhead at a beach bar at sunset") and it builds a full prompt and negative prompt, or press **Random woman** to have it pick everything.

It's a single file, `index.html`. Open it in any browser (phone or computer). There's nothing to install.

## How to use

1. **Type an idea** (or tap one of the example chips), then press **✨ Build from my idea**.
   The generator keeps your idea and fills in only the details you didn't mention.
   If you write "redhead", it won't add a second hair color. If you write "beach", it won't add another location.
2. Or press **🎲 Random woman** for a completely random prompt.
3. Tap **Copy**, paste into Tensor.Art's prompt and negative prompt boxes, and generate.

## Options

| Option | What it does |
| --- | --- |
| **Content** | SFW, Spicy (lingerie, swimwear, suggestive), or NSFW (nude). You confirm 18+ the first time you pick Spicy or NSFW. |
| **Detail** | **Simple**: short prompts with the basics. **Detailed** (default): adds makeup, face features, jewelry, shoes, gaze, background details, mood and color palette. **Max**: everything, including nails, composition, atmosphere and skin realism. |
| **Style** | Photorealistic, cinematic, analog film, fashion editorial, anime, semi-realistic, fantasy art, 3D render, oil painting, comic. |
| **Model type** | **SD / SDXL**: comma-separated tags. **Pony**: adds `score_9…` and `rating_…` tags. **Flux**: natural sentences. |
| **Theme** | **Any theme** picks one at random, or the one your idea matches. **Mix themes** takes the scene from one theme and the outfit from another. **No theme** uses plain studio backdrops and everyday clothes. You can also pick one of 22 themes: beach, fantasy, cyberpunk, gothic, office, gym, cozy home, glamour, pin-up, nature, sci-fi, streetwear, boudoir, noir, western, winter, steampunk, music festival, rock/punk, traditional Japan, European getaway, biker/garage. |
| **Pose** | Any pose, or one type: standing, sitting, lying down, kneeling, walking & dancing, from behind, leaning & bending, crouching, close-up gestures. There are about 100 poses, with extra ones unlocked at Spicy and NSFW. |
| **How many** | Makes 1–5 variations at once. |
| **Fine-tune** | Lock any of 26 details while everything else stays random. They're grouped under Her look, Outfit, Pose & mood, and Scene & camera. |
| **♥ Save** | Keeps prompts you like. They're stored in your browser only. |

Each result also shows suggested starting settings (size, steps, CFG, sampler) for the model type you picked.

## Safety rules built in

- Every prompt describes a fictional **adult** woman. Auto-generated ages are 21+, and "adult woman" is always in the prompt.
- The negative prompt always excludes childlike results.
- Ideas with words suggesting a minor, ages under 18, non-consent, or real identifiable people (celebrities, "my girlfriend", etc.) are refused.
- "girl" in your idea is rewritten as "woman".
- NSFW means nudity and sensual poses. It doesn't generate sex acts.
