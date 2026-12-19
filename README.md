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
| **Content** | SFW, Spicy (lingerie, swimwear, suggestive), NSFW (nude), or Explicit (fully exposed, explicit solo poses and expressions). You confirm 18+ the first time you pick anything above SFW. |
| **Detail** | **Simple**: short prompts with the basics. **Detailed** (default): adds makeup, face features, jewelry, shoes, gaze, background details, mood and color palette. **Max**: everything, including nails, composition, atmosphere and skin realism. |
| **Style** | Photorealistic, cinematic, analog film, fashion editorial, anime, semi-realistic, fantasy art, 3D render, oil painting, comic. |
| **Model type** | **SD / SDXL**: comma-separated tags. **Pony**: adds `score_9…` and `rating_…` tags. **Flux**: natural sentences. |
| **Theme** | **Any theme** picks one at random, or the one your idea matches. **Mix themes** takes the scene from one theme and the outfit from another. **No theme** uses plain studio backdrops and everyday clothes. You can also pick one of 22 themes: beach, fantasy, cyberpunk, gothic, office, gym, cozy home, glamour, pin-up, nature, sci-fi, streetwear, boudoir, noir, western, winter, steampunk, music festival, rock/punk, traditional Japan, European getaway, biker/garage. Each theme has 8–11 settings and its own outfits at every content level. |
| **Outfit** | **Match the theme** (default) dresses her for the theme. **Any style** picks a random clothing style each time, whatever the theme. Or pick one of 23 styles: casual, elegant, party & club, office, sporty, cozy, lingerie, swimwear, streetwear, edgy & punk, goth, latex, pin-up, boho, western, winter, fantasy, sci-fi, steampunk, Japanese, biker, costumes, bridal. |
| **Pose** | Any pose, or one type: standing, sitting, lying down, kneeling, walking & dancing, from behind, leaning & bending, crouching, close-up gestures. There are 146 poses, with extra ones unlocked at Spicy, NSFW and Explicit. |
| **Mix & match** | Four switches, all on by default: **Outfits**, **Poses**, **Expressions**, **Hairstyles**. When one is on, that part is built from random pieces instead of picked from a fixed list (see below). Turn a switch off to use the fixed lists only. |
| **Camera & lens names** | Off by default, so prompts don't name a camera, lens or film stock. Turn it on to add them ("85mm lens, f/1.4", "shot on Kodak Portra 400"). |
| **How many** | Makes 1–5 variations at once. |
| **Fine-tune** | Lock any of 29 details while everything else stays random. They're grouped under Her look, Outfit, Pose & mood, and Scene & camera. |
| **♥ Save** | Keeps prompts you like. They're stored in your browser only. |

Each result also shows suggested starting settings (size, steps, CFG, sampler) for the model type you picked.

## Mix & match

- **Outfits** are put together from about 600 clothing pieces (tops, bottoms, dresses, jackets, legwear, lingerie and swim sets) in 30 colors, chosen to suit the theme or the style picked in the **Outfit** menu. Each theme also keeps its own signature outfits in the mix.
  - **SFW**: a dress, or a top and bottom, sometimes with a jacket and legwear.
  - **Spicy**: lingerie or swim sets, short or sheer dresses, or a jacket worn open over a lingerie set.
  - **NSFW**: the same pieces paired with nudity, for example "topless, wearing only a pencil skirt", "nude, a leather jacket slipping off her shoulders", or "nude except for thigh-high stockings".
  - **Explicit**: always leaves her breasts and pussy bare, for example "wearing only an open-cup lace bra and crotchless panties", "her top pushed up over her bare breasts and jeans pulled down to her knees", or "naked except for a leather harness".
  - To keep every mixed outfit in one color, lock **Outfit color** under Fine-tune.
- **Expressions** combine 36 moods, sometimes blending two ("shy yet playful"), each with its own mouth, eyes, cheeks and brows. Explicit adds moods like aroused, lustful, ecstatic, naughty and dominant.
- **Poses** combine a body position with arms, head, torso and legs, and follow the **Pose** type you picked. They skip pockets, straps or waistbands the outfit doesn't have.
- **Hairstyles** combine length, texture and how it's worn (ponytail, bun, braids, half-up, pinned up, and more), plus short cuts and textured styles, bangs or a part, highlights or ombre, and hair accessories.

At NSFW and Explicit, the prompt also describes her nipples, and at Explicit her pubic hair, but only when the outfit leaves them bare. Both can be locked under Fine-tune.

A locked detail always wins over the mixer.

## Safety rules built in

- Every prompt describes a fictional **adult** woman. Auto-generated ages are 21+, and "adult woman" is always in the prompt.
- The negative prompt always excludes childlike results.
- Ideas with words suggesting a minor, ages under 18, non-consent, real identifiable people (celebrities, "my girlfriend", etc.), incest or gore are refused. Animals are refused in anything above SFW.
- Anime and comic styles add "mature female" and keep childlike body types in the negative prompt for anything above SFW.
- "girl" in your idea is rewritten as "woman".
- NSFW means nudity and sensual poses. Explicit adds fully exposed nudity and explicit solo poses. Neither generates sex acts, partners or toys.
