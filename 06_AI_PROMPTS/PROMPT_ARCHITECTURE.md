# Prompt Architecture

## Purpose

Prompts are written as model-agnostic production specifications first. Model-specific adaptations and settings will be added later after the ComfyUI workflow is selected. No prompt requires an external image that is not generated and approved inside this project.

## Seven prompt layers

1. Project visual language
2. Character identity
3. Environment identity
4. Shot action
5. Cinematography
6. Continuity constraints
7. Negative constraints

## Project visual language

Photorealistic cinematic drama set in Mumbai, India, within an urban middle-class Hindu family context. Restrained surrealism, natural skin texture, believable materials, physically plausible lighting, controlled camera language, cinematic 16:9 composition, emotionally intimate live-action realism, no decorative spectacle.

## Reference hierarchy

1. Approved character reference
2. Approved environment reference
3. Approved wardrobe/prop reference
4. Shot-specific written description
5. Model-specific settings

Internal IDs such as `CHAR_001` and `ENV_001` are production labels. The actual reference images must be loaded into ComfyUI.

State suffixes such as `CHAR_001_FACELESS` describe the approved visual state of the same protagonist reference; they are not separate characters.

## Faceless-state rule

The protagonist’s face is visible before `INT-004`, becomes faceless at `INT-004`, and remains faceless in all later adult present-day shots until the mother’s tear touches him. The face returns only after tear contact. Never request a video-model face morph.

## Prompt record fields

```text
SHOT_ID:
TIME_RANGE:
LYRIC_OR_INSTRUMENTAL:
STORY_PURPOSE:
CHARACTER_REFERENCES:
ENVIRONMENT_REFERENCE:
WARDROBE:
PROPS:
START_STATE:
ACTION:
END_STATE:
CAMERA:
LIGHTING:
COLOR:
STILL_PROMPT:
ANIMATION_PROMPT:
NEGATIVE_CONSTRAINTS:
CONTINUITY_CHECK:
MODEL_SETTINGS:
APPROVAL_STATUS:
```

## Quality rules

- One primary action per video clip.
- Still-image and animation prompts remain separate.
- Do not rely on readable AI-generated documents, phone text, signage or logos.
- Avoid vague adjectives without visible meaning.
- Preserve camera geography and screen direction.
- Record reference filenames, prompt version, seed, model, resolution and output filename after generation.
