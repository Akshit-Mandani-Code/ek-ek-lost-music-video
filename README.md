# AI Cinematic Music Video Production Setup

Reusable production structure for AI-assisted cinematic music videos.

## Core principle

Every shot is a controlled production unit. Approved character references, environment references, shot specifications, prompts, and continuity notes should be recorded before generation.

## Workflow

1. Break down the music and story into scenes, beats, timestamps, and emotions.
2. Build character bibles and approve identity references.
3. Build environment/location bibles and approve visual references.
4. Create the storyboard and shot list.
5. Generate and approve keyframes.
6. Animate approved keyframes into short video clips.
7. Assemble, synchronize, grade, and render the final video.

## Folder guide

- `00_ADMIN` — project decisions, registries, naming rules, and status tracking.
- `01_MUSIC` — music files, stems, timing, and timeline data.
- `02_STORY` — story, scene breakdown, and narrative beats.
- `03_CHARACTERS` — one folder per recurring character.
- `04_ENVIRONMENTS` — one folder per recurring location.
- `05_STORYBOARD` — scenes, boards, and shot planning.
- `06_KEYFRAMES` — approved still frames for animation.
- `07_VIDEO_GENERATION` — generated clips, revisions, and metadata.
- `08_FINAL_EDIT` — editing project files, proxies, and intermediate exports.
- `09_FINAL_RENDER` — review renders and delivery masters.
- `10_PROMPTS` — reserved for future prompt architecture and reusable techniques; generation-ready prompts are kept outside this repository.
- `11_REFERENCES` — external references, research, and visual inspiration.
- `12_ARCHIVE` — superseded or completed material.

## Current approved planning documents

- `00_ADMIN/FINAL_CONTINUITY_AUDIT.md` — continuity and cultural-setting audit.
- `00_ADMIN/TECHNICAL_PIPELINE_AND_MODEL_PLAN.md` — local ComfyUI, model, hardware and reference-conditioning plan.
- `00_ADMIN/NEXT_STEPS_BEFORE_GENERATION.md` — short preparation checklist before starting ComfyUI.
- `01_MUSIC/FINAL_AUDIO_TIMELINE.md` — verified lyrics, timestamps, gaps and final cut.
- `02_STORY/SCENE_BREAKDOWN.md` — approved story progression.
- `03_CHARACTERS/REFERENCE_PLAN.md` — protagonist and mother reference requirements.
- `04_ENVIRONMENTS/REFERENCE_PLAN.md` — Mumbai environment reference order and requirements.
- `05_STORYBOARD/FINAL_APPROVED_SHOT_LIST.md` — locked story-level shot list.
- `06_AI_PROMPTS/PROMPT_ARCHITECTURE.md` — prompt layers, reference hierarchy and continuity rules.
- `06_KEYFRAMES/KEYFRAME_PRODUCTION_PLAN.md` — still-generation order and approval checklist.

Generation-ready image, character-reference, environment-reference and keyframe prompt files are intentionally excluded. The approved creative ideas remain in the story, character, environment, storyboard and continuity documents.

## Recommended defaults

- Generate short clips and assemble them in the edit.
- Prefer image-to-video from approved keyframes for identity and continuity.
- Track character IDs, environment IDs, shot IDs, and prompt versions.
- Keep source assets separate from approved assets and final renders.
- Treat the setup as a template; create each actual music video as a separate project folder beside this setup.

## Suggested tools

ComfyUI as the workflow hub; FLUX or SDXL for images; reference/pose controls such as IP-Adapter, PuLID, InstantID, or ControlNet where appropriate; Wan-class video models for short image-to-video clips; DaVinci Resolve for editing, synchronization, grading, and finishing.
