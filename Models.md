# Models

SenseNova-U1.6 needs **one file**: the checkpoint holds both towers of the model - the "understanding" tower that reads the prompt and the reference pictures, and the "generation" tower that draws - and the model works on pixels, so there is no VAE. This page lists the files that were checked, where they go and what has not been tested.

The extension recognizes a checkpoint by its **tensor names and shapes**, not by its file name. Files laid out as upstream's release (Hugging Face names, as in SenseNova's and Comfy-Org's files) and files saved from ComfyUI after its conversion are both read.

## Folders

| Part | Forge folder | Selected in |
| --- | --- | --- |
| Checkpoint (`.safetensors` or `.gguf`) | `models/Stable-diffusion` | the checkpoint selector |
| LoRAs | `models/Lora` | the prompt, `<lora:name:weight>`, or the LoRA tab |
| Text encoder, VAE | not needed | leave **VAE / Text Encoder** empty |

## Recommended file

| Part | File | Size |
| --- | --- | ---: |
| Checkpoint | [`sensenova_u1.6_8b_mot_int8_convrot.safetensors`](https://huggingface.co/Comfy-Org/SenseNova-U1/blob/main/checkpoints/sensenova_u1.6_8b_mot_int8_convrot.safetensors) (Comfy-Org) | 17.6 GB |

The fastest in our tests (90 s for a 2048×2048 picture with loading, 79-84 s once loaded), 32.2 dB against bf16 on the standing fox, and used for every editing and LoRA test.

## Checkpoints

Sizes are in GB as Hugging Face lists them. Times and peaks are for the [standing fox](https://github.com/eduardoabreu81/sensenova-forge-neo/wiki/Format-Comparisons#standing-fox) at 2048×2048, 50 steps, loading included, on an A40.

| File | Size | Status |
| --- | ---: | --- |
| [`sensenova_u1.6_8b_mot_int8_convrot.safetensors`](https://huggingface.co/Comfy-Org/SenseNova-U1/blob/main/checkpoints/sensenova_u1.6_8b_mot_int8_convrot.safetensors) (Comfy-Org) | 17.6 GB | **Recommended.** 90 s, 25.1 GiB peak. |
| [`sensenova_u1.6_8b_mot_bf16.safetensors`](https://huggingface.co/Comfy-Org/SenseNova-U1/blob/main/checkpoints/sensenova_u1.6_8b_mot_bf16.safetensors) (Comfy-Org) | 35.1 GB | **Works.** The reference for the comparisons and for the ComfyUI parity check. 219 s, 35.9 GiB. |
| [`SenseNova-U1.6-INT8-ConvRot-W8A8.safetensors`](https://huggingface.co/sensenova/SenseNova-U1.6-8B-MoT-Native/blob/main/SenseNova-U1.6-INT8-ConvRot-W8A8.safetensors) (SenseNova, Native) | 18.9 GB | **Works.** The same INT8 ConvRot storage as Comfy-Org's file; the extension adds the markers Forge's INT8 layers read. 152 s, 34.6 GiB with its first picture, 20.5 GiB with the next. 29.9 dB. |
| [`SenseNova-U1.6-FP8-E4M3FN-W8A8.safetensors`](https://huggingface.co/sensenova/SenseNova-U1.6-8B-MoT-Native/blob/main/SenseNova-U1.6-FP8-E4M3FN-W8A8.safetensors) (SenseNova, Native) | 18.9 GB | **Works.** Its per-channel FP8 is not a layout Forge's FP8 layers take, so it is **converted to INT8 ConvRot when it loads**, layer by layer (the console says `[SenseNova] FP8 Native: converted to INT8-ConvRot at load`). The closest to bf16 (34.4 dB). 221 s with the conversion, 20.5 GiB. |
| [`SenseNova-U1.6-8B-MoT-FP8`](https://huggingface.co/gpuworks/SenseNova-U1.6-8B-MoT-FP8) (gpuworks, made for vLLM-Omni) | 18.9 GB merged | **Works, after merging its shards** (see below). One FP8 scale per tensor; converted to INT8 ConvRot at load like Native FP8. 30.6 dB. 219 s, 20.7 GiB. |
| [`SenseNova-U1.6-8B-MoT-Q4_0.gguf`](https://huggingface.co/sensenova/SenseNova-U1.6-8B-MoT-GGUF/blob/main/SenseNova-U1.6-8B-MoT-Q4_0.gguf) (SenseNova) | 12.3 GB | **Works.** The attention and MLP layers in Q4_0; the other tensors are stored as F32 in the file and loaded as bf16. 23.4 dB, same pose and anatomy. 179 s, 19.2 GiB; 12.2 GiB on its next picture. |
| `SenseNova-U1.6-8B-MoT-Q6_K.gguf`, `-Q8_0.gguf` (SenseNova) | 16.6 / 20.7 GB | **Not tested.** Same layout as the Q4_0 file, so they go through the same code. |
| `SenseNova-U1.6-BF16.safetensors` (SenseNova, Native) | 35.1 GB | **Not tested.** |
| Other GGUF conversions on Hugging Face | | **Not tested.** A SenseNova file without the understanding tower is refused with a message (see [Troubleshooting](https://github.com/eduardoabreu81/sensenova-forge-neo/wiki/Troubleshooting)). |

The same prompt and seed in every format, side by side: [Format Comparisons](https://github.com/eduardoabreu81/sensenova-forge-neo/wiki/Format-Comparisons).

### Merging the gpuworks shards

Forge Neo loads one file per checkpoint, and gpuworks' FP8 is published as five shards (`model-00001-of-00005.safetensors` ... `model-00005-of-00005.safetensors`) with a `model.safetensors.index.json`. For the test they were merged into one `SenseNova-U1.6-gpuworks-FP8.safetensors` (1704 tensors, 18.9 GB) with a small streaming script that is not part of the extension; merging takes about twice the file's size in free disk space while the shards are still there. Put the merged file in `models/Stable-diffusion`. If you have no reason to prefer this file, SenseNova's Native FP8 is a single file with a higher PSNR.

## LoRAs

| File | Size | Status |
| --- | ---: | --- |
| [`sensenova_u1.6_8b_mot_8step_lora_bf16.safetensors`](https://huggingface.co/Comfy-Org/SenseNova-U1/blob/main/loras/sensenova_u1.6_8b_mot_8step_lora_bf16.safetensors) (Comfy-Org) | | **Works** with the int8 checkpoint: 8 steps, CFG 1. |
| [`SenseNova-U1.6-8B-MoT-LoRA-4step-v1.0-ComfyUI.safetensors`](https://huggingface.co/sensenova/SenseNova-U1.6-8B-MoT-LoRAs/blob/main/SenseNova-U1.6-8B-MoT-LoRA-4step-v1.0-ComfyUI.safetensors) (SenseNova) | | **Works** with the int8 checkpoint: 4 steps, CFG 1. |

The two LoRAs together are about 1.6 GB. They were only tested with the int8 checkpoint; with the other formats they have not been tried. Other files in SenseNova's LoRA repository were not tested. See [Turbo LoRAs](https://github.com/eduardoabreu81/sensenova-forge-neo/wiki/Turbo-LoRAs).

## The model

[SenseNova-U1.6-8B-MoT](https://huggingface.co/sensenova/SenseNova-U1.6-8B-MoT) by SenseTime / OpenSenseNova, Apache License 2.0. It is one 8B Qwen3-style language model with two sets of weights ("mixture of transformers"): the understanding tower reads the prompt and the reference pictures, the generation tower draws the picture while attending to what the understanding tower read. One image token is a 32×32-pixel patch. More in [Technical Details](https://github.com/eduardoabreu81/sensenova-forge-neo/wiki/Technical-Details).
