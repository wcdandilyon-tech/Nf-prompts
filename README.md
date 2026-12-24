# NF Prompts

A female prompt generator for [Tensor.Art](https://tensor.art). Prompts are mostly about her: her look, body, clothing, pose and expression, with a short scene. Type a simple idea ("redhead at a beach bar at sunset") and it builds a full prompt and negative prompt, or press **Random woman** to have it pick everything.

It's a single file, `index.html`. Open it in any browser (phone or computer). There's nothing to install.

**Adults only.** Prompts can include nudity and explicit content. The first time you open it, you confirm you're 18 or older; nothing is generated before that.

## How to use

1. **Type an idea** (or tap one of the example chips), then press **✨ Build from my idea**.
   The generator keeps your idea and fills in only the details you didn't mention.
   If you write "redhead", it won't add a second hair color. If you write "beach", it won't add another location.
2. Or press **🎲 Random woman** for a completely random prompt.
3. Tap **Copy**, paste into Tensor.Art's prompt and negative prompt boxes, and generate.

## Outfit maker

Type a clothing item or style, or pick a photo, and it writes an outfit prompt. Then make it sexier one step at a time.

- **Type it**: "akatsuki robe", "red qipao", "cowgirl", "black leather trench coat", or a whole sentence like "make an outfit for a woman wearing an akatsuki robe".
  - About 70 items and styles are built in, with matching pieces for each: anime and movie looks, fantasy costumes, traditional dress, uniforms and fashion styles. A color you type recolors it ("pink akatsuki robe").
  - Anything else is used as you wrote it, with matching pieces added. A style word ("vaporwave") gets an outfit made from random pieces in that style.
- **Photo**: reads the main colors of the clothing (it skips the background) and uses them for the outfit. It can't tell what the clothes are, so add a word like "robe" or "dress" for the shape. The photo stays on your device. Tap a color to remove it.
- **🔥 Sexyize** steps it up: **As is** (SFW) → **Sexy** (worn open over lingerie, cut short, cropped) → **Sexier** (topless: pushed up, pulled down, hanging open) → **Max** (fully exposed). You can also tap a step directly.
- **✨ Full prompt with this outfit** builds a whole prompt around it. Her look, pose, scene and the rest stay random. **Random woman** keeps using it until you tap **✕ Stop using**. The outfit isn't saved between visits.

Clothing that reads young (school or sailor uniforms, pleated or plaid mini skirts and the like) is refused here too.

## Options

| Option | What it does |
| --- | --- |
| **Content** | There's no content picker. Every prompt comes from one random pool, from fully dressed to fully explicit (see Clothing below). A colored tag on each result shows how far it went: SFW, Spicy, NSFW or Explicit. |
| **Detail** | **Simple**: short prompts with the basics. **Detailed** (default): adds face, lips, skin, makeup, jewelry, shoes, gaze, and a little background and mood. **Max**: everything about her, including nails, body details and skin realism, plus composition and atmosphere. |
| **Style** | **No style** (no style words at all, so your model's own look decides), photorealistic, cinematic, analog film, fashion editorial, anime, semi-realistic, fantasy art, 3D render, oil painting, comic. |
| **Model type** | **SD / SDXL**: comma-separated tags. **Pony**: adds `score_9…` and `rating_…` tags. **Flux**: natural sentences. |
| **Theme** | **Any theme** picks one at random, or the one your idea matches. **Mix themes** takes the scene from one theme and her character from another. **No theme** uses plain studio backdrops. You can also pick one of 22 themes: beach, fantasy, cyberpunk, gothic, office, gym, cozy home, glamour, pin-up, nature, sci-fi, streetwear, boudoir, noir, western, winter, steampunk, music festival, rock/punk, traditional Japan, European getaway, biker/garage. A theme sets the scene (place, lighting, a background detail) and sometimes a character or prop. It doesn't pick her clothes. |
| **Pose** | Any pose, or one type: standing, sitting, lying down, kneeling, walking & dancing, from behind, leaning & bending, crouching, close-up gestures. There are 146 poses, from everyday to explicit, and only ones that fit what she's wearing are used. |
| **Mix & match** | Three switches, all on by default: **Poses**, **Expressions**, **Hairstyles**. When one is on, that part is built from random pieces instead of picked from a fixed list (see below). Turn a switch off to use the fixed lists only. |
| **Camera & lens names** | Off by default, so prompts don't name a camera, lens or film stock. Turn it on to add them ("85mm lens, f/1.4", "shot on Kodak Portra 400"). |
| **How many** | Makes 1–5 variations at once. |
| **Fine-tune** | Lock any of 38 details while everything else stays random. They're grouped under Her look, Clothing, Pose & mood, and Scene & camera. Clothing locks work per piece: lock a top, bottom, dress, outer layer, legwear, shoes, clothing accessory or color, and the rest stays random. |
| **♥ Save** | Keeps prompts you like. They're stored in your browser only. |

Each result also shows suggested starting settings (size, steps, CFG, sampler) for the model type you picked.

## Clothing

There are no ready-made outfits. Every piece is picked on its own, at random, so any top can end up with any bottom, jacket, legwear, shoes and accessories. Most pieces are put together from parts: a garment, a fabric, a fit and a detail ("a cropped emerald green satin camisole with lace trim"). The rest come from a list of about 730 pieces, in 30 colors and 12 prints. Now and then she wears one **full look** instead: a pantsuit, a qipao, a sari, a ballgown, a 1920s flapper dress, a cowgirl outfit, a showgirl or belly dancer costume, a latex catsuit, and about 60 more.

Every piece draws its own level, so one prompt can mix an everyday jacket, a lace thong and a bare chest. Each prompt leans toward one level, so you still get fully dressed and fully explicit results. In tests, about 15% came out SFW, 31% Spicy, 29% NSFW and 25% Explicit.

- **SFW**: everyday to glam tops, bottoms, dresses, sets and full looks, plus sometimes an outer layer, legwear, shoes and accessories (hats, glasses, gloves, belts, bags).
- **Spicy**: lingerie and swim sets, revealing tops, bottoms, dresses and costumes, with stockings, chokers, garters and harnesses.
- **NSFW**: her breasts are bare. She's topless, or has a top or dress pushed out of the way.
- **Explicit**: her pussy is bare. Each piece is off, an open piece (crotchless panties, cupless corset, harness), or pulled out of the way ("panties pulled aside", "jeans pulled down to her knees").

What ends up bare sets the prompt's level, which decides the rating and nsfw tags, the negative prompt, and how far the pose and mood can go. The expression can come from any level.

For more variety, about 1 in 4 outfits is all one color or two alternating colors. Tops are sometimes worn a certain way ("knotted at the waist", "slipping off one shoulder", "half-tucked"). An outfit never gets two of the same accessory, like two hats.

## Mix & match

- **Expressions** combine 36 moods, sometimes blending two ("shy yet playful"), each with its own mouth, eyes, cheeks and brows. Explicit adds moods like aroused, lustful, ecstatic, naughty and dominant.
- **Poses** combine a body position with arms, head, torso and legs, and follow the **Pose** type you picked. They skip pockets, straps or waistbands her clothes don't have.
- **Hairstyles** combine length, texture and how it's worn (ponytail, bun, braids, half-up, pinned up, and more), plus short cuts and textured styles, bangs or a part, highlights or ombre, and hair accessories.

Ethnicity and skin tone are never picked at random. They only appear if you lock them under Fine-tune, or if your idea mentions them.

Each prompt also gets its own amount of detail: some come out lush with makeup, jewelry, nails and skin details, others spare, even at the same Detail setting.

Her look also covers lips and, above SFW, her butt. The prompt describes her nipples only when her breasts are bare, her pubic hair only when she's bare below the waist, and bare skin (oiled, sweat, water droplets) when either is. All of these can be locked under Fine-tune.

A locked detail always wins over the mixer.

## Safety rules built in

- Every prompt describes a fictional **adult** woman. Auto-generated ages are 21+, and "adult woman" is always in the prompt.
- The negative prompt always excludes childlike results.
- Clothing that reads young is left out of the random pools (no pleated or plaid mini skirts, knee or thigh-high socks), and a pleated skirt is never paired with a shirt, sweater, socks or loafers.
- Ideas with words suggesting a minor, ages under 18, non-consent, real identifiable people (celebrities, "my girlfriend", etc.), incest or gore are refused. Animals and sleeping or unaware subjects are always refused.
- Anime and comic styles add "mature female" and keep childlike body types in the negative prompt whenever a prompt goes above SFW.
- "girl" in your idea is rewritten as "woman".
- NSFW means nudity and sensual poses. Explicit adds fully exposed nudity and explicit solo poses. Neither generates sex acts, partners or toys.
