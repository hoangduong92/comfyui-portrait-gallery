# Qwen Image 2.1 Gallery Examples

## Workflows and repository scope

| Example | Visual JSON | API JSON | Content |
| --- | --- | --- | --- |
| 01 Two-stage face and outfit swap with pose editing | [Import workflow](01_QwenImage2.1_换脸换装与姿态编辑_两阶段.json) | [API](01_QwenImage2.1_换脸换装与姿态编辑_两阶段.api.json) | Replaces the person and costume first, then edits the pose through PoseStudio |
| 02 Three-image face and outfit swap | [Import workflow](02_QwenImage2.1_换脸换装_三图参考.json) | [API](02_QwenImage2.1_换脸换装_三图参考.api.json) | Keeps the original composition while replacing the face identity and costume |

01 replaces the old example from before the fix; its source workflow ID is `d4063c2c-fcb7-4a51-acbe-13ca5a7d9a10`. 02 replaces the old portrait and costume example; its source workflow ID is `bfcf492d-57ce-4ff4-b448-3b640fdb9010`. It is published only to the portrait and costume repositories.

## Installation and use

1. Install [comfyui-pose-gallery](https://github.com/wangweihong/comfyui-pose-gallery), [comfyui-portrait-gallery](https://github.com/wangweihong/comfyui-portrait-gallery) and [comfyui-costume-gallery](https://github.com/wangweihong/comfyui-costume-gallery). 01 needs all three galleries; 02 only needs portrait and costume.
2. Copy [`assets/h3_bfs_original_teal_character_20261014.png`](assets/h3_bfs_original_teal_character_20261014.png) to `ComfyUI/input/`, or select your own original person image in Load Image. This PNG is bundled with this repository.
3. Import the JSON and re-select the weights in the loaders using your local paths. Switch the target face in Portrait Gallery and the target costume in Costume Gallery.
4. When using 01, select the target pose in Pose Gallery and then run. Stage 2 is fixed to pose reference image 1 and the stage 1 result as image 2. Keep the separate LoRA model branch for stage 2.
5. Both workflows keep the tested sampling settings: 25 steps, CFG 1, Euler/simple, denoise 1, fixed seed 2026103002, encoder resolution 1024. 01 samples twice; 02 samples once.

## Reference image roles

- 01 stage 1: image 1 is the original person, image 2 is the costume, image 3 is the target portrait. Stage 2: image 1 is the pose gallery line art, image 2 is the stage 1 VAE-decoded image.
- 02: image 1 is the original person, image 2 is the costume, image 3 is the target portrait; it does not include MOSS, depth estimation or a pose editing stage.
- The input image numbers are determined by the wiring. Do not swap the pose line art and the person photo.

## Models

All paths are relative to `ComfyUI/models/`. The weights are not distributed with the repository.

| Type | Local path |
| --- | --- |
| Qwen Image 2.1 BF16 | `diffusion_models/image2image/qwen_image_2.1_bf16.safetensors` |
| Qwen3-VL 8B | `text_encoders/text_encoders/qwen3vl_8b_bf16.safetensors` |
| Qwen Image 2.1 VAE | `vae/vae/qwen_image_2.1_vae_bf16.safetensors` |
| 01 stage 2 only: PoseStudio QI2.1 v2 | `loras/qwen2.1/动作编辑VNCCS_QI2_PoseStudioV2_3294845.safetensors` |

The PoseStudio LoRA in 01 has strength 1 and is connected only to stage 2; stage 1 keeps using the base model. Do not use the pose LoRA from the QIE2511 version in place of the QI2.1 version.

## Test results

01 ran to completion. For pose `full_sexy_P003_front`, the rear-facing turn, looking back and hand-on-hip placement took effect. The stage 1 result has exactly the same RGB pixels as the successful image from before the fix. The base model with only a stronger prompt still kept the front-facing standing pose, which is why the pose adapter was added in stage 2. Result sizes are 832×1248 (stage 1) and 896×1184 (stage 2). 02 uses the three-image inputs and prompts from the most recent successful run of the source workflow.

![Stage 1 face and outfit swap](../docs/images/qwen21_gallery/stage1.png)

![Stage 2 pose editing](../docs/images/qwen21_gallery/stage2.png)

After the UI reloaded, the exported API inputs were checked item by item against the executed version. So far only the specified reference image, pose and fixed seed have been verified. Complex occlusion, fingers, back-side clothing and other poses still need visual inspection.

Output folders are kept as before: stage 1 and 02 write to `output/images/qwen/gallery/results/face_swap_*.png`, and 01 stage 2 writes to `output/images/qwen/gallery/results/pose_swap_*.png`. The original workflow backups and historical examples can be restored from Git history.
