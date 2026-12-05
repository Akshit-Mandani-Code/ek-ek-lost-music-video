# Keyframe Production Plan

No keyframes have been generated. This document defines the approval workflow.

## Generation order

1. Generate `OPEN-001` through `OPEN-005` as a visual continuity test.
2. Generate `INT-001` through `INT-003` using the same bathroom reference and protagonist identity.
3. Create the approved normal reflection state for `INT-003`.
4. Create the controlled faceless reflection state for `INT-004` as a separate still state.
5. Generate the remaining approved keyframes in shot-tracker order: bedroom, station, office memory, university/application, doorway, mother-lap, newborn memory, tear, face return and final pullback.
6. Review the transition between the normal and faceless states in editing before any video generation.

## Required inputs per keyframe

- Approved character reference filename
- Approved environment reference filename
- Shot ID and time range
- Still prompt version
- Negative constraints
- ComfyUI workflow JSON
- Model and checkpoint
- Seed and sampler settings

## Approval checklist

- Correct Mumbai apartment design
- Correct 20–25-year-old protagonist
- Correct charcoal hoodie
- Correct hood position
- Correct face/faceless state
- Correct mirror and bathroom geometry
- Correct object continuity
- No accidental readable text or logos
- No malformed hands, fingers or reflections
- Correct cinematic composition and screen direction

## Naming convention

```text
EKL_[SHOT_ID]_KEYFRAME_v001_[candidate-or-approved].png
```

Examples:

```text
EKL_OPEN-001_KEYFRAME_v001_candidate.png
EKL_INT-003_KEYFRAME_v001_approved.png
EKL_INT-004_KEYFRAME_v001_approved_faceless.png
```

## Generation boundary

The keyframe stage creates still images only. Image-to-video generation begins only after the corresponding still is approved and its continuity checklist passes.

## Complete-project keyframe coverage

Each approved shot from `OPEN-001` through `END-005` requires a keyframe generated from the approved character and environment references, reviewed against the continuity audit, and marked approved before animation. Generation-ready prompts are intentionally maintained outside this repository.
