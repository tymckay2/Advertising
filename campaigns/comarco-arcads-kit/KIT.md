# Comarco × Arcads — Creative Kit (manual / web app)

Everything you need to make Comarco ads by hand in the Arcads web app (no API needed).
Upload the images in `images/`, paste the text blocks, and use the settings listed for each ad.

**Audience:** buyers at grocery chains and restaurant/QSR chains (category managers, culinary/R&D, procurement).
**Channels:** TikTok, Instagram (Reels + Feed), YouTube (Shorts + in-stream).
**Approach:** food glamour first, then people enjoying it, then the business pitch ("Your brand. Our kitchen. Since 1978.").

> ⚠️ **Never** put Publix, Papa John's, or any other real brand's name, logo, store, uniform or packaging in an ad. Use them only for ad targeting. All settings below are generic.

---

## 1. What to upload to Arcads

| File (in `images/`) | What it is | Use it for |
|---|---|---|
| `00-comarco-logo.png` | Logo, transparent PNG, 404×122 | End cards and corner watermark. **Small — keep it small on screen.** |
| `01-breaded-eggplant-cropped.png` | Breaded eggplant slices on lettuce (red corner graphic already cropped off) | Ad 1 reference. ⚠️ Low-res (428×300): ask Comarco for a bigger photo. The original is `01-breaded-eggplant.png`. |
| `02-mozzarella-sticks.jpg` | Mozz sticks + marinara, cheese pull | Ad 2 reference |
| `03-onion-petals.jpg` | Onion petals around a dip | Ad 3 / sampler |
| `04-jalapeno-poppers.jpg` | Cream-cheese poppers | Ad 3 / sampler |
| `05-cheese-curds.jpg` | Cheese curds in a basket | Ad 3 / sampler |
| `06-mushrooms.jpg` | Fried mushrooms | Sampler / extra stills |
| `07-zucchini-fries.jpg` | Zucchini fries + ranch | Sampler / extra stills |
| `08-breaded-ravioli.jpg` | Toasted ravioli + marinara | Sampler / extra stills |
| `09-brownie-bites.jpg` | Fried brownie bites | Dessert variation |
| `10-cookie-bites.jpg` | Fried cookie bites | Dessert variation |
| `11-copacking-plant.jpg` | Comarco production line | Ad 5 (trust / "our kitchen") |

---

## 2. Product profile (paste into Arcads → create a Product)

**Product name**
```
Comarco Products — Co-Packing & Private Label Appetizers
```

**Website**
```
https://comarco.net
```

**Description**
```
Comarco Products is a family-owned food co-packer in Palatka, Florida, making frozen breaded appetizers and snacks since 1978. We produce private-label and co-packed breaded eggplant (our specialty), mozzarella sticks, cheese curds, onion petals, jalapeño poppers, mushrooms, zucchini fries, breaded ravioli, brownie bites and cookie bites for grocery chains and restaurant brands. Our plant is SQF-inspected and FDA-compliant (USDA EST #17555), with IQF freezing, par-fry capability and nationwide logistics. Customers stay with us for consistent quality, honest pricing and top-notch customer service.
```

**Target audience**
```
Food industry decision-makers: category managers, culinary/R&D and procurement teams at grocery chains, restaurant chains, pizzerias and food-service distributors looking for a reliable co-packer or private-label supplier of frozen appetizers.
```

**Key selling points**
```
- Family-owned co-packer since 1978
- The leader in breaded eggplant
- SQF-inspected, FDA-compliant plant, USDA EST #17555
- IQF freezing and par-fry capability
- Private label: your brand, our kitchen
- Nationwide logistics, honest pricing, top-notch customer service
```

**Call to action:** `Partner with Comarco — comarco.net` · Phone: `386.530.3544`

---

## 3. The ads

General settings for every video: **9:16** for TikTok, Reels and Shorts; **16:9** for YouTube in-stream. Turn sound **on** where the model offers it.
The prompts ask for **no on-screen text**, so add captions, the logo and the end card afterwards (see section 4).

### Ad 1 — "The Eggplant Hero" (food glamour, no people)
- **Model:** Seedance 2.0 (fallbacks: Veo 3.1, Kling 3.0)
- **Length:** 15s · **Aspect:** 9:16 · **Reference image:** `01-breaded-eggplant-cropped.png`

```
15 second premium food commercial, slow-motion macro food cinematography, warm and mouth-watering. Using the attached photo as the product reference: golden hand-breaded eggplant slices with a crisp, uneven, craggy crumb coating, visible seasoning flecks, tender purple-edged eggplant inside. Set on a dark slate surface with warm amber backlight and soft wisps of steam rising.
Shot 1 (0-3s): extreme macro of the golden crumb crust, steam curling up, crumbs sparkling in the backlight.
Shot 2 (3-7s): a fork presses into a slice in slow motion, the crust crackles and breaks, revealing soft steaming eggplant inside.
Shot 3 (7-11s): a slice is lifted and topped with bright marinara and melting mozzarella, sauce slowly dripping.
Shot 4 (11-15s): hero shot of a plated eggplant parmesan on a rustic restaurant table, slow push-in, warm cozy light.
Audio: sharp crunch, sizzle, soft warm restaurant ambience, no music lyrics, no voiceover.
Realistic textures, natural steam, appetizing warm color grade, shallow depth of field. No subtitles, no captions, no text overlays, no logos, no brand names.
```

### Ad 2 — "Game Day Cheese Pull" (food glamour → people eating)
**Step A — still image (start frame)**
- **Model:** Nano Banana 2 (or Nano Banana Pro) · **Aspect:** 9:16 · **Reference:** `02-mozzarella-sticks.jpg`
```
Photorealistic candid photo, shot on iPhone, warm living-room lamp light. A group of three friends in their late 20s on a couch watching a game, one man pulling a golden breaded mozzarella stick apart with a long stretchy cheese pull, about to dip it into a bowl of marinara on the coffee table. The mozzarella sticks match the attached reference photo: crisp golden breading, melted white mozzarella. Natural skin texture with visible pores and slight unevenness, relaxed happy expressions, slight motion blur on the cheese, casual clothes with no logos, unbranded generic TV glow in background. No text, no logos, no brand names.
```
**Step B — animate it**
- **Model:** Veo 3.1 with the approved still as the **start frame** (or Seedance 2.0 image-to-video) · **Length:** 8s · **Aspect:** 9:16
```
The cheese stretches in a long slow pull, he dips the mozzarella stick into the marinara and takes a big crunchy bite, eyes closing in enjoyment. His friend reaches over and grabs one from the plate, laughing. The woman leans in, glancing at the TV then back, nodding. Natural handheld phone camera movement, slight shake, realistic crunch sounds, friendly laughter, faint game commentary. Dialogue (man, mouth half full, casual): "Okay... these are dangerously good." No subtitles, no captions, no text overlays, no logos.
```

### Ad 3 — "The Appetizer Sampler" (restaurant diners)
- **Model:** Seedance 2.0 · **Length:** 15s · **Aspect:** 9:16
- **Reference images (up to 3):** `03-onion-petals.jpg`, `04-jalapeno-poppers.jpg`, `05-cheese-curds.jpg`
```
15 second restaurant food commercial, handheld cinematic food photography, lively and appetizing. Using the attached photos as product references: golden battered onion petals, cream-cheese jalapeño poppers and fried cheese curds.
Shot 1 (0-3s): a fry basket lifts out of bubbling oil in slow motion, golden appetizers glistening, oil droplets flying, steam bursting.
Shot 2 (3-6s): a server sets a wooden sampler board down on a busy casual restaurant table: onion petals around a dip, poppers, a basket of cheese curds.
Shot 3 (6-11s): a mix of diners reach in at once. A woman bites a jalapeño popper and the cream cheese stretches. A man dunks an onion petal and crunches. Everyone laughing and talking.
Shot 4 (11-15s): overhead shot of the half-eaten board, hands still grabbing, warm golden light.
Audio: crunches, sizzle, upbeat restaurant chatter and laughter, no lyrics, no voiceover.
Natural skin texture, candid expressions, realistic food textures with uneven golden breading and visible crumbs. Generic unbranded restaurant, staff in plain black aprons with no logos. No subtitles, no captions, no text overlays, no logos, no brand names.
```

### Ad 4 — "Your Brand, Our Kitchen" (talking AI actor, the B2B pitch)
- **In Arcads:** pick an **AI actor** who reads as a chef, food-service owner or friendly operations lead (apron or chef coat, kitchen background). Paste the script. **Length:** about 25–30s · **Aspect:** 9:16
- Cut in clips from Ads 1–3 and `11-copacking-plant.jpg` as b-roll if the editor allows.

**Script (about 28s)**
```
If you sell appetizers, listen up.
Those golden mozzarella sticks, the crispy onion petals, the breaded eggplant your customers keep ordering again?
Somebody has to make them — consistently, safely, at scale.
That's us. Comarco Products. Family-owned since 1978.
We co-pack and private-label frozen appetizers for grocery and restaurant brands — SQF-inspected, FDA-compliant, with nationwide shipping.
Your brand. Our kitchen.
Let's build something remarkable together — visit comarco dot net.
```

**Shorter hook variants to A/B test (first line only):**
```
Your customers already love these. Here's who makes them.
```
```
The best-selling appetizer on your menu could have your name on it.
```
```
POV: you found a co-packer that actually picks up the phone.
```

### Ad 5 — "Behind the Crunch" (trust: plant + process)
- **Model:** Kling 3.0 (b-roll) or Seedance 2.0 · **Length:** 10s · **Aspect:** 9:16 or 16:9 · **Reference:** `11-copacking-plant.jpg`
```
10 second documentary-style food manufacturing b-roll, clean and bright. Using the attached photo as the setting reference: a spotless stainless-steel food production line in a modern plant. Workers in white coats, hairnets and gloves inspect trays of golden breaded appetizers on a moving conveyor; a tray of fresh breaded eggplant slices rolls into a freezer tunnel with cold mist drifting out; close-up of gloved hands lifting a perfectly breaded mozzarella stick for inspection. Smooth slow tracking shots, bright even lighting, realistic machinery sounds. No subtitles, no captions, no text overlays, no logos.
```

### Feed stills (Instagram Feed / Facebook) — 3 images
- **Model:** Nano Banana 2 · **Aspect:** **4:5** · attach the matching product photo as the reference for each

**Still 1 — Eggplant parm hero**
```
Photorealistic food photography, overhead 45-degree angle, warm natural window light. A rustic plate of golden breaded eggplant parmesan with bubbling mozzarella and bright marinara, fresh basil, on a dark wood table with a linen napkin and a fork. Matches the attached breaded eggplant reference. Visible crispy crumb texture, gentle steam, shallow depth of field. Leave clean empty space at the top for a headline. No text, no logos.
```
**Still 2 — The sampler spread**
```
Photorealistic overhead food photography of a generous appetizer spread on a wooden board: golden onion petals around a creamy dip, cheese curds, jalapeño poppers, mozzarella sticks with marinara, zucchini fries with ranch. Matches the attached reference photos. Several hands reaching in from the edges, warm party lighting, crumbs on the table. Leave clean space at the bottom for text. No text, no logos.
```
**Still 3 — The first bite**
```
Photorealistic candid close-up, shot on iPhone, warm restaurant light. A smiling woman in her 30s taking a bite of a golden breaded mozzarella stick with a long cheese pull, eyes crinkled with enjoyment, slightly out-of-focus friends behind her. Natural skin texture with visible pores. Matches the attached mozzarella stick reference. No text, no logos, no brand names.
```

---

## 4. Text to add afterwards (Arcads editor, CapCut, or the platform's own editor)

**End card (last 3 seconds of every video):** logo + these lines
```
Your brand. Our kitchen.
Co-packing & private label since 1978
comarco.net
```

**On-screen hook captions (first 2 seconds):**
- Ad 1: `The leader in breaded eggplant 🍆`
- Ad 2: `The cheese pull your customers want`
- Ad 3: `Every appetizer on this board… made by one partner`
- Ad 5: `SQF-inspected. FDA-compliant. Since 1978.`

**Headlines for feed stills:**
- Still 1: `Menu-ready breaded eggplant — with your name on it`
- Still 2: `One co-packer. Your whole appetizer menu.`
- Still 3: `Crave-worthy, consistent, private label.`

---

## 5. Post copy (captions)

**TikTok**
```
POV: the appetizers your customers can't stop ordering 🤤 We co-pack & private-label breaded eggplant, mozz sticks, onion petals and more for grocery + restaurant brands. Family-owned since 1978. 🔗 comarco.net
#foodservice #privatelabel #copacking #restaurantowner #grocery #appetizers #foodbusiness #frozenfood
```

**Instagram (Reels + Feed)**
```
Golden. Crispy. Consistent. 🧀🍆
Comarco Products has been co-packing and private-labeling frozen appetizers for grocery and restaurant brands since 1978: breaded eggplant, mozzarella sticks, cheese curds, onion petals, jalapeño poppers and more.
✔️ SQF-inspected, FDA-compliant
✔️ IQF & par-fry capability
✔️ Nationwide logistics
Your brand. Our kitchen. Let's build something remarkable together → link in bio
#privatelabel #copacker #foodservice #restaurantbusiness #grocerybuyer #appetizers #foodmanufacturing
```

**YouTube (Shorts title + description / in-stream headline)**
```
Title: Who Really Makes Your Favorite Appetizers? 🧀 | Comarco Products
Description: Since 1978, Comarco Products has co-packed and private-labeled frozen breaded appetizers for grocery chains and restaurant brands, from the leader in breaded eggplant to mozzarella sticks, onion petals and more. SQF-inspected, FDA-compliant, nationwide logistics. Partner with us: https://comarco.net · 386.530.3544
```

---

## 6. Quick settings cheat sheet

| Ad | Model | Aspect | Length | Reference upload |
|---|---|---|---|---|
| 1 Eggplant Hero | Seedance 2.0 | 9:16 | 15s | 01 |
| 2 Game Day (still) | Nano Banana 2 | 9:16 | — | 02 |
| 2 Game Day (video) | Veo 3.1 start frame | 9:16 | 8s | approved still |
| 3 Sampler | Seedance 2.0 | 9:16 | 15s | 03, 04, 05 |
| 4 Your Brand, Our Kitchen | AI actor + script | 9:16 | ~28s | (b-roll: 11 + clips) |
| 5 Behind the Crunch | Kling 3.0 | 9:16 / 16:9 | 10s | 11 |
| Feed stills ×3 | Nano Banana 2 | 4:5 | — | matching product photo |

**Tips:** make the cheap stills first and only animate the ones you like. If food looks plastic, add "realistic, uneven golden breading, visible crumbs, natural steam". If text or logos appear anyway, regenerate, or crop and cover them in editing. Always check the credit cost Arcads shows before you generate.

---

## 7. Still needed from Comarco (makes the ads much better)
1. **High-resolution logo** (SVG, AI, EPS or a large PNG) and **brand colors** (the logo looks royal blue and white).
2. **A larger breaded-eggplant photo** (the website one is small and has a red graphic in the corner).
3. **Written OK** to use their product photos and logo in ads, if you're running these for them.
4. Any **real stats** they're happy to share (pounds per year, years with key customers, number of SKUs). Never make up numbers.
5. Where leads should go: website contact form, phone, or a dedicated landing page / email.

---

## 8. AI actor scripts (Arcads "pick an actor + write a script" flow)

How to use: in Arcads, choose the **actor**, paste **only the script text** into the script box (no stage directions), and attach the listed **food photos** to the product/b-roll. Pacing is about 2.5 words per second. All claims come from comarco.net.

### Script A — "The Chef" (restaurant & QSR buyers) · ~30s
- **Actor:** man or woman, 35–55, chef coat or apron, commercial-kitchen background, warm and confident
- **Food to include:** Breaded Eggplant (`01-breaded-eggplant-cropped.png`), Mozzarella Sticks (`02`)
```
I've run kitchens for twenty years, and here's the truth about appetizers.
Your guests remember the crunch.
Golden breaded eggplant. Mozzarella sticks with that perfect cheese pull.
But making them in-house, every shift, the same way? That's tough.
Comarco Products makes them for you. Family-owned since 1978, and honestly the leader in breaded eggplant.
Fully cooked, flash frozen, menu-ready.
Your menu. Our kitchen. Check out comarco dot net.
```

### Script B — "The Frozen Aisle" (grocery private label) · ~30s
- **Actor:** woman or man, 30–45, business-casual, bright modern office or kitchen, upbeat
- **Food to include:** Mozzarella Sticks (`02`), Onion Petals (`03`), Jalapeño Poppers (`04`)
```
If you're building a private label frozen appetizer line, this is for you.
Mozzarella sticks. Crispy onion petals. Jalapeño poppers, cream cheese or cheddar.
All with your brand on the box.
Comarco Products has been co-packing since 1978.
SQF-inspected, FDA-compliant, with IQF freezing and nationwide logistics.
And they're known for honest pricing and customer service that actually calls you back.
Your brand. Our kitchen. Visit comarco dot net.
```

### Script C — "The Pizzeria Owner" (pizza & casual dining chains) · ~25s
- **Actor:** man or woman, 30–50, casual pizzeria setting, friendly and down-to-earth
- **Food to include:** Mozzarella Sticks (`02`), Breaded Ravioli (`08`), Brownie Bites (`09`)
```
Want a bigger ticket on every order? Add sides people can't resist.
Mozzarella sticks with marinara. Toasted breaded ravioli.
And for dessert, warm brownie bites.
Comarco Products makes all of it, ready to fry and serve.
Consistent every time, shipped nationwide.
Let's build something remarkable together. comarco dot net.
```

### Script D — "First Bite" (short UGC taste test for TikTok/Reels) · ~15s
- **Actor:** 20s–30s, casual clothes, at a kitchen counter or restaurant booth, natural and excited
- **Food to include:** Cheese Curds (`05`), Jalapeño Poppers (`04`)
```
Okay, I need to talk about these.
Fried cheese curds. Crispy outside, melty inside.
And these jalapeño poppers? Stuffed with cream cheese.
Restaurants, if these aren't on your menu yet, you're missing out.
```

### Script E — "Sweet Add-On" (dessert upsell) · ~15s
- **Actor:** 25–45, warm bakery-style or restaurant setting, playful
- **Food to include:** Brownie Bites (`09`), Cookie Bites (`10`)
```
Everyone saves room for dessert when it's this easy.
Crunchy brownie bites. Golden cookie bites.
Ready to fry, ready to sell.
From Comarco Products, co-packing since 1978. comarco dot net.
```

**Tips:** test 2–3 different actors per script, since the actor matters as much as the words. Swap in the alternative opening lines from Ad 4. Add the end card from section 4 to every version.
