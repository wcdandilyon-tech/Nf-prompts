# NF Prompts

A female prompt generator for [Tensor.Art](https://tensor.art). Prompts are mostly about her: her look, body, clothing, pose and expression, with a short scene. Type a simple idea ("redhead at a beach bar at sunset") and it builds a full prompt and negative prompt, or press **Random woman** to have it pick everything.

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
| **Content** | SFW, Spicy (lingerie, swimwear, suggestive), NSFW (nude), Explicit (fully exposed, explicit solo poses and expressions), or **🎲 All**, which puts all four in one random pool (see below). You confirm 18+ the first time you pick anything above SFW. |
| **Detail** | **Simple**: short prompts with the basics. **Detailed** (default): adds face, lips, skin, makeup, jewelry, shoes, gaze, and a little background and mood. **Max**: everything about her, including nails, body details and skin realism, plus composition and atmosphere. |
| **Style** | **No style** (no style words at all, so your model's own look decides), photorealistic, cinematic, analog film, fashion editorial, anime, semi-realistic, fantasy art, 3D render, oil painting, comic. |
| **Model type** | **SD / SDXL**: comma-separated tags. **Pony**: adds `score_9…` and `rating_…` tags. **Flux**: natural sentences. |
| **Theme** | **Any theme** picks one at random, or the one your idea matches. **Mix themes** takes the scene from one theme and her character from another. **No theme** uses plain studio backdrops. You can also pick one of 22 themes: beach, fantasy, cyberpunk, gothic, office, gym, cozy home, glamour, pin-up, nature, sci-fi, streetwear, boudoir, noir, western, winter, steampunk, music festival, rock/punk, traditional Japan, European getaway, biker/garage. A theme sets the scene (place, lighting, a background detail) and sometimes a character or prop. It doesn't pick her clothes. |
| **Pose** | Any pose, or one type: standing, sitting, lying down, kneeling, walking & dancing, from behind, leaning & bending, crouching, close-up gestures. There are 146 poses, with extra ones unlocked at Spicy, NSFW and Explicit (All uses every one). |
| **Mix & match** | Three switches, all on by default: **Poses**, **Expressions**, **Hairstyles**. When one is on, that part is built from random pieces instead of picked from a fixed list (see below). Turn a switch off to use the fixed lists only. |
| **Camera & lens names** | Off by default, so prompts don't name a camera, lens or film stock. Turn it on to add them ("85mm lens, f/1.4", "shot on Kodak Portra 400"). |
| **How many** | Makes 1–5 variations at once. |
| **Fine-tune** | Lock any of 38 details while everything else stays random. They're grouped under Her look, Clothing, Pose & mood, and Scene & camera. Clothing locks work per piece: lock a top, bottom, dress, outer layer, legwear, shoes, clothing accessory or color, and the rest stays random. |
| **♥ Save** | Keeps prompts you like. They're stored in your browser only. |

Each result also shows suggested starting settings (size, steps, CFG, sampler) for the model type you picked.

## Clothing

There are no ready-made outfits. Every piece is picked on its own, at random, so any top can end up with any bottom, jacket, legwear, shoes and accessories. Half the time a piece comes from a list of about 670, and half the time it's put together from parts: a garment, a fabric, a fit and a detail ("a cropped emerald green satin camisole with lace trim"), in 30 colors and 12 prints. The pools depend on the content level:

- **SFW**: everyday to glam tops, bottoms and dresses, plus sometimes an outer layer, legwear, shoes and accessories (hats, glasses, gloves, belts, bags).
- **Spicy**: lingerie and swim sets, revealing tops, bottoms and dresses, mixed with SFW pieces (at least one piece is always spicy), with stockings, chokers, garters and harnesses.
- **NSFW**: her breasts are always bare. She's completely nude, topless with a bottom or panties on, or has a top or dress pushed out of the way, sometimes with an open jacket, stockings or accessories.
- **Explicit**: her breasts and pussy are always bare. Each piece is either off, an open piece (open-cup bra, crotchless panties, cupless corset, harness, bodystocking), or pulled out of the way ("panties pulled aside", "jeans pulled down to her knees", "top pushed up over her bare breasts").
- **🎲 All**: every piece draws its own level, so one prompt can mix an SFW jacket, a spicy thong and a bare chest. Each prompt leans toward one level, so you still get plenty of fully SFW and fully explicit results. What ends up bare decides the prompt's real level, which sets the rating and nsfw tags, the negative prompt and how far the pose and mood can go. The result shows it as, for example, "ALL → NSFW". The expression is drawn from all four levels.

## Mix & match

- **Expressions** combine 36 moods, sometimes blending two ("shy yet playful"), each with its own mouth, eyes, cheeks and brows. Explicit adds moods like aroused, lustful, ecstatic, naughty and dominant.
- **Poses** combine a body position with arms, head, torso and legs, and follow the **Pose** type you picked. They skip pockets, straps or waistbands her clothes don't have.
- **Hairstyles** combine length, texture and how it's worn (ponytail, bun, braids, half-up, pinned up, and more), plus short cuts and textured styles, bangs or a part, highlights or ombre, and hair accessories.

Ethnicity and skin tone are never picked at random. They only appear if you lock them under Fine-tune, or if your idea mentions them.

Each prompt also gets its own amount of detail: some come out lush with makeup, jewelry, nails and skin details, others spare, even at the same Detail setting.

Her look also covers lips and her butt from Spicy up. At NSFW and Explicit the prompt describes her nipples and bare skin (oiled, sweat, water droplets), and at Explicit her pubic hair, but only when the clothing leaves them bare. All of these can be locked under Fine-tune.

A locked detail always wins over the mixer.

## Safety rules built in

- Every prompt describes a fictional **adult** woman. Auto-generated ages are 21+, and "adult woman" is always in the prompt.
- The negative prompt always excludes childlike results.
- Clothing that reads young is left out of the random pools (no pleated or plaid mini skirts, knee or thigh-high socks), and a pleated skirt is never paired with a shirt, sweater, socks or loafers.
- Ideas with words suggesting a minor, ages under 18, non-consent, real identifiable people (celebrities, "my girlfriend", etc.), incest or gore are refused. Animals are refused in anything above SFW.
- Anime and comic styles add "mature female" and keep childlike body types in the negative prompt for anything above SFW.
- "girl" in your idea is rewritten as "woman".
- NSFW means nudity and sensual poses. Explicit adds fully exposed nudity and explicit solo poses. Neither generates sex acts, partners or toys.
