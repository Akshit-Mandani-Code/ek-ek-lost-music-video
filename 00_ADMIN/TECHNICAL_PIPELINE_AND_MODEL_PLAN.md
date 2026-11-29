# Technical Pipeline and Model Plan

## Objective

Create the music video locally through ComfyUI using downloaded model weights and local reference images. The workflow must preserve the protagonist, mother, Mumbai environments, wardrobe and faceless-state continuity across short cinematic shots without depending on paid image or video APIs.

## Hardware target

- GPU: NVIDIA RTX 4090 with 24 GB VRAM
- System RAM: 64 GB recommended for CPU offloading and video workflows
- Storage: fast NVMe SSD with space for ComfyUI, checkpoints, custom nodes, reference images, outputs and video caches
- Output target: 1920×1080 edit; generate practical 480p/720p clips and upscale or finish in the editor only when necessary
- Operating system: Windows or Linux with a CUDA-compatible PyTorch/ComfyUI installation

GPU VRAM and system RAM are different resources. A 24 GB GPU does not replace the need for adequate system memory.

## Local model stack

### Image and reference stage — Qwen-Image-Edit-2509

Use Qwen-Image-Edit-2509 for local image generation, reference combination, controlled edits and keyframe preparation. It supports multi-image editing, but the official guidance identifies 1–3 input images as the strongest practical range. Do not depend on passing a large collection of references in one operation.

Official repository: https://github.com/QwenLM/Qwen-Image

### Primary video stage — HunyuanVideo 1.5 I2V

Use HunyuanVideo 1.5 Image-to-Video as the primary video generator for approved still keyframes. Use short clips with one main movement. Start with 480p or a conservative 720p workflow, CPU offloading and short durations, then test quality before scaling up.

Official repository: https://github.com/Tencent-Hunyuan/HunyuanVideo-1.5

The official project documents ComfyUI support, I2V checkpoints, offloading and 480p/720p workflows. The model uses the Tencent Hunyuan Community License; review its terms before commercial distribution or offering a service based on it.

### Fallback and faster testing — Wan2.2 TI2V-5B

Use Wan2.2 TI2V-5B for faster tests, alternate shots or when HunyuanVideo is too slow or memory-intensive. It supports text-and-image-to-video, 720p and 24 fps according to the official repository.

Official repository: https://github.com/Wan-Video/Wan2.2

Wan2.2 is distributed under Apache 2.0, but all bundled components and workflow dependencies should still be checked before commercial release.

## Reference-conditioning principle

Internal IDs are project labels only. Models do not understand `CHAR_001` or `ENV_003` as identity tokens. ComfyUI must receive the actual reference images through `Load Image` and model-specific conditioning nodes.

Use this sequence:

```text
Character references + environment references + pose/layout guidance
        ↓
Qwen image/reference workflow
        ↓
One approved shot keyframe
        ↓
HunyuanVideo or Wan image-to-video workflow
        ↓
Short approved clip
```

## Multi-reference strategy

Do not send every project image directly into the video model.

### Identity preparation

1. Combine protagonist face, body and hoodie references into one approved identity image.
2. Combine mother identity and wardrobe references into one approved identity image.
3. Create one approved environment image per location.
4. Use the approved identity and environment images to create each shot keyframe.
5. Feed the approved keyframe—not a collection of unrelated references—into image-to-video.

### Two-character shot

For a mother-and-son shot:

1. Load the approved protagonist reference.
2. Load the approved mother reference.
3. Load the approved environment reference.
4. Add pose, depth or composition guidance if needed.
5. Generate and approve one coherent two-person keyframe.
6. Animate that keyframe.

## ComfyUI workflow roles

### Still/keyframe workflow

Typical components:

- Checkpoint/model loader
- Load Image nodes for approved references
- Image-edit or reference-conditioning nodes
- Optional ControlNet/depth/pose guidance
- Positive and negative text conditioning
- Sampler
- VAE decode
- Preview and Save Image
- Workflow metadata saved with the output

### Video workflow

Typical components:

- Approved keyframe Load Image node
- Video model loader
- Image-to-video conditioning
- Motion prompt
- Optional camera/pose control
- Short frame count
- Sampler and VAE decode
- Video combine/export
- Preview and Save Video

The video prompt should describe one primary movement only. Generate 4–8 second clips and assemble them in DaVinci Resolve.

## Character consistency rules

- Always reuse the approved protagonist identity reference.
- Always reuse the approved mother identity reference.
- Keep the charcoal hoodie identical in color, construction and material.
- Keep the mother’s saree, tied-back hair and understated jewellery consistent within each period.
- Preserve body proportions, age range and silhouette.
- Do not regenerate the protagonist from text alone for each shot.

## Faceless-state rules

- The normal reflection is used through `INT-004`.
- The faceless state begins at `INT-005`.
- The adult protagonist stays faceless in all later present-day shots.
- Do not pass a normal-face reference into a faceless-shot video workflow if it may restore the face.
- Preserve head shape, hood, body, clothing and lighting.
- Restore the face only after the mother’s tear touches him.
- Use a controlled still-state transition, shadow, physical obstruction or editorial composite; never request an uncontrolled face morph.

## Local/free-use policy

The intended pipeline is local and does not require paid APIs. Do not install workflows that silently call hosted endpoints. Before running a workflow, verify:

- No API key is requested.
- Model weights are downloaded locally.
- Custom nodes do not transmit images externally.
- The model license is recorded.
- Commercial-use restrictions are understood before monetization.

## Reproducibility record

For every approved image or video, record:

```text
Shot ID:
Character reference filenames:
Environment reference filename:
Model/checkpoint:
Custom nodes:
Model version:
Prompt version:
Negative prompt version:
Seed:
Sampler:
Steps:
CFG/guidance:
Resolution:
Frame rate:
Frame count/duration:
Output filename:
Approval status:
Continuity notes:
```

## Official technical references

- ComfyUI: https://github.com/Comfy-Org/ComfyUI
- Qwen-Image and Qwen-Image-Edit-2509: https://github.com/QwenLM/Qwen-Image
- HunyuanVideo 1.5: https://github.com/Tencent-Hunyuan/HunyuanVideo-1.5
- Wan2.2: https://github.com/Wan-Video/Wan2.2
