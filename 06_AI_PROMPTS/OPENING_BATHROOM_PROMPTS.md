# Opening and Bathroom Prompt Pack

No images or videos have been generated. These are approved prompt specifications for later ComfyUI work.

## Shared still prefix

```text
Photorealistic cinematic drama set in Mumbai, India, in an urban middle-class Hindu family home, restrained surrealism, natural Indian skin texture, believable domestic materials, physically plausible lighting, controlled live-action cinematography, cinematic 16:9 composition, no text, no logos, no watermark.
```

## Shared negative constraints

```text
No face drift, no age change, no wardrobe change, no extra fingers, no malformed hands, no duplicated objects, no distorted mirror geometry, no warped architecture, no plastic skin, no beauty retouching, no readable fake text, no logos, no watermark, no supernatural glow, no horror transformation, no black-hole hood, no face morphing.
```

## OPEN-001 — Mother’s Call Arrives

- Time: `00:00–00:02`
- References: `CHAR_001_PROTAGONIST`, `ENV_002`
- Props: `PROP_003` phone
- Start state: Phone lies on a modest bedroom surface.
- End state: Incoming call from mother is visible without requiring readable text.

### Still prompt

```text
Close-up of a plain modern smartphone on a modest Mumbai apartment bedroom surface, the screen indicating an incoming call from the protagonist’s mother through a simple non-readable call interface, soft cool early-morning or evening practical light, restrained loneliness, nearby charcoal fabric and the edge of a dark diary barely visible, realistic reflections and materials, shallow but readable focus, cinematic 16:9.
```

### Animation prompt

```text
Keep the phone and camera nearly locked. Show one subtle incoming-call vibration on the surface. No hand enters yet. Preserve the phone shape, lighting and bedroom geography.
```

## OPEN-002 — Missed Call

- Time: `00:02–00:04`
- References: `ENV_002`, same phone state
- Start state: Call has ended.
- End state: Protagonist’s hand turns the phone face down.

### Still prompt

```text
Close-up in the same Mumbai bedroom: the plain smartphone now shows a simple non-readable missed-call state, the young protagonist’s hand reaching toward it, charcoal hoodie sleeve visible, modest bedroom surface, diary edge nearby, cool restrained light, realistic hand anatomy, cinematic 16:9.
```

### Animation prompt

```text
One slow action: the hand reaches in, turns the phone face down and withdraws. Keep the camera almost locked. No dramatic gesture, no readable screen text and no object changes.
```

## OPEN-003 — Diary and Achievement

- Time: `00:04–00:06`
- References: `ENV_002`, `PROP_001`, `PROP_006`
- Start state: Phone is face down.
- End state: Diary and brushed-metal hackathon plaque are visible together.

### Still prompt

```text
Photorealistic close-up of a contemporary matte charcoal A5 diary beside a small brushed-metal rectangular hackathon achievement plaque on a low black base, on the same modest Mumbai bedroom surface, plain designs with no readable text or logos, phone face down nearby, soft muted practical light, restrained signs of a young engineer’s life, cinematic 16:9.
```

### Animation prompt

```text
Use a very slow controlled camera slide across the phone, diary and achievement plaque. No hands, no new objects, no text reveal. Preserve the exact object shapes and positions.
```

## OPEN-004 — Crossing the Room

- Time: `00:06–00:08`
- References: `CHAR_001_PROTAGONIST`, `ENV_002`
- Start state: Objects remain on the surface.
- End state: Protagonist exits toward the bathroom.

### Still prompt

```text
Wide restrained cinematic view of the same modest Mumbai bedroom, the 20–25-year-old Indian protagonist crossing the background toward the bathroom, wearing the same plain charcoal pullover hoodie, face not emphasized, phone, diary and achievement plaque remaining in the foreground, cool muted light, believable apartment geometry, cinematic 16:9.
```

### Animation prompt

```text
The protagonist walks slowly across the background toward the bathroom entrance. Keep the camera fixed and the foreground objects still. One simple movement, natural tired posture, no sudden turn, no wardrobe change.
```

## OPEN-005 — Bathroom Reveal

- Time: `00:08–00:09.497`
- References: `CHAR_001_PROTAGONIST`, `ENV_001`
- Start state: Protagonist approaches the basin.
- End state: He stops at the mirror as the lyric begins.

### Still prompt

```text
Photorealistic cinematic over-shoulder view entering the same modest Mumbai apartment bathroom, the 20–25-year-old Indian protagonist in a plain charcoal pullover hoodie with hood up stopping at the washbasin before a believable mirror, his normal physical face and reflection both visible, cool-neutral practical lighting, quiet anticipation, fixed bathroom geometry, cinematic 16:9.
```

### Animation prompt

```text
The protagonist takes one slow step into the bathroom and stops at the basin. Use a subtle camera settle, then hold. Preserve the normal face, reflection, hood position and bathroom layout. No faceless effect before INT-005.
```

## INT-001 — Mirror Recognition

- Time: `00:09.497–00:12.608`
- Lyric: `एक-एक करके सब कुछ खो रहा हूँ,`
- References: `CHAR_001_PROTAGONIST`, `ENV_001`
- Start state: He is already at the mirror.
- End state: He searches his reflection with tired eyes.

### Still prompt

```text
Intimate medium shot of the same 20–25-year-old Indian man already standing at the bathroom basin, hood up, looking directly into his own believable mirror reflection, tired eyes, charcoal pullover hoodie, physically correct mirror alignment, cool-neutral practical light, restrained psychological drama, cinematic 16:9.
```

### Animation prompt

```text
Almost locked camera with a very subtle push-in. His eyes make a small searching movement across his reflection, followed by one slow breath. Keep the physical face and reflection synchronized.
```

## INT-003 — Confusion Registers

- Time: `00:12.608–00:14.998`
- Lyric: `हर छोटी बात पर कंफ्यूज हो रहा हूँ,`
- References: same as INT-001
- Start state: Eyes fixed on reflection.
- End state: Attention becomes unstable.

### Still prompt

```text
Tight cinematic close-up of the same young Indian man in the same Mumbai bathroom and charcoal hoodie with hood up, eyes slightly unfocused and brow subtly tense as he studies his reflection, believable mirror geometry, realistic tired skin, restrained performance, cool-neutral light, cinematic 16:9.
```

### Animation prompt

```text
Show only a small eye movement, slight head tilt and one restrained breath. Keep identity, age, hairstyle, hoodie and mirror geometry unchanged.
```

## INT-004 — Water Splash

- Time: `00:14.998–00:18.676`
- Lyric: `जिंदगी में खुद को इतना कमजोर देखकर और दुखी हो रहा हूँ,`
- References: same as INT-001 plus `ENV_001`
- Start state: He breaks eye contact.
- End state: Water has reached his face; he remains exhausted.

### Still prompt

```text
Photorealistic medium shot of the same 20–25-year-old Indian man at the bathroom basin, hood up, hands lifting water toward his face, emotionally weakened but restrained, plain charcoal pullover hoodie, physically plausible droplets, fixed mirror and basin geometry, muted cool-neutral practical light, cinematic 16:9.
```

### Animation prompt

```text
One simple action: both hands move toward the face and water falls under gravity. Add one tired breath and minimal shoulder movement. Keep camera almost locked and preserve identity, hoodie, hood and bathroom layout.
```

## INT-005 — Faceless Reflection State

- Time: `00:18.676–00:22.448`
- Lyric: `एक-एक करके मैं सब कुछ खो रहा हूँ।`
- References: approved INT-004 still plus `ENV_001`
- Start state: Normal reflection after water splash.
- End state: Reflection’s facial information is obscured; head, hood and body remain normal.

### Still prompt

```text
Matching photorealistic cinematic bathroom composition from the approved INT-004 layout: the same young man, same charcoal hoodie and hood position, same mirror, basin and lighting, with the reflection’s facial information obscured by controlled shadow or a physical partial obstruction while the head shape, hood, body and clothing remain physically normal, grounded psychological metaphor, no horror, cinematic 16:9.
```

### Animation/editing prompt

```text
Prefer an editorial transition between the approved normal-reflection still and the approved faceless-reflection still. If animated, use only a subtle change in shadow or obstruction. Do not request a face morph. After this state begins, preserve the adult protagonist as faceless until the mother’s tear touches him.
```

## Shared negative constraints for this pack

```text
No face morphing, no face restoration before the mother’s tear, no condensation, no defocused reflection, no melted skin, no gore, no black void inside the hood, no glowing eyes, no supernatural transformation, no horror styling, no extra people, no changing bathroom, no changing hoodie, no fake readable text, no logos, no watermark, no camera warping, no extra limbs or fingers.
```

## Model settings

To be completed after the ComfyUI model and workflow are selected:

```text
MODEL:
MODEL_VERSION:
REFERENCE_NODES:
CONTROL_NODES:
RESOLUTION:
SEED:
SAMPLER:
STEPS:
GUIDANCE:
OUTPUT_FILENAME:
```
