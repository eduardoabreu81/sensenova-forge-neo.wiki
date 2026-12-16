# Technical details

How the extension runs SenseNova-U1.6 inside Forge Neo. (On reForge, reForge's own SenseNova draws, and the extension only adds to it.) For everyday use, see [Getting Started](https://github.com/eduardoabreu81/sensenova-forge-neo/wiki/Getting-Started).

## Overview

Forge Neo itself loads the checkpoint with its own loader, samples with its own samplers and schedules, applies LoRAs and manages memory as it does for any model. The extension teaches Forge what SenseNova is, at runtime. It installs no Python packages and **changes no Forge Neo file**: everything is added by hooks when the extension starts, after a check that the Forge Neo it runs on has every piece it builds on, and anything that is not SenseNova goes through Forge's original code untouched.

The model code is ported from ComfyUI's SenseNova support (commit `5f0d863`), with the behavior of SenseNova-U1's reference implementation (commit `d2d9bd1`); the structure follows this author's MOSS-Image extension for Forge Neo.

## The model

SenseNova-U1.6-8B-MoT is **one 8B language model with two sets of weights** - a "mixture of transformers":

- **Understanding tower** (`language_model.*`, `vision_model.*`): a Qwen3-8B-style decoder - 42 layers, width 4096, 32 query and 8 key/value heads of 128, SwiGLU MLP to 12288 - with a vision patch embedding for reference pictures. It reads the prompt, in upstream's chat template, and the reference pictures, and keeps the **keys and values of every layer**.
- **Generation tower** (the `*_mot_gen` weights and `fm_modules.*`): the same shape, reading the noisy picture and attending to the understanding tower's keys and values. It predicts the clean picture directly.
- **Pixel space:** no VAE. One image token is a 32×32-pixel patch (a 16-pixel patch, merged 2×2); a pixel-shuffle head turns tokens back into pixels.
- **3D RoPE:** in each head, one half is rotated by the time index (theta 5,000,000) and the other half split into height and width quarters (theta 10,000), each half with its own norm.

## Inside a generation

1. **Loading.** Forge's loader puts the whole file under the diffusion model's prefix. The extension's model description splits it: the understanding tower becomes Forge's "text encoder", the generation tower the "diffusion model", and the VAE is an identity with no weights. Upstream's and ComfyUI's key layouts are both read. The generation tower goes through Forge's generic DiT load and the understanding tower through its Qwen3 text-encoder load, so dtype, quantization (INT8 ConvRot, FP8, GGUF), offload and LoRA handling are Forge's own. The text encoder is stored in bf16 where the GPU has it (Forge's default fp16 overflows in this model).
2. **Other formats.** Before the split, SenseNova's own releases are made ready for Forge's layers: GGUF tensors stored as F32 become bf16 (the quantized ones stay as they are); Native INT8 ConvRot linears get the `comfy_quant` markers Forge's mixed-precision layers read (the same bytes ComfyUI's converter writes); Native and gpuworks FP8 linears are dequantized and requantized to INT8 ConvRot layer by layer, on the GPU when there is one, with comfy-kitchen's own quantizer when it is installed and an identical torch fallback otherwise.
3. **The prompt.** Each prompt is put in upstream's chat template - SenseNova-U1.6's system message, the user's text, then the assistant turn opened with an empty think block and `<img>` - and run once through the understanding tower. The keys and values of all 42 layers are **packed into one tensor per prompt** (one header row, then one row per token), so Forge's own prompt cache, scheduling, batching of the positive and negative passes and device moves handle it like any text conditioning. The header stores the time index the image starts at as two base-128 digits, which survive Forge's cast to bf16.
4. **References.** The img2img picture (when the setting allows) and ImageStitch's pictures are kept as pictures when Forge "encodes" them, resized to upstream's budget (about 4 MP each for one or two), normalized with ImageNet statistics and put in the user turn, each as `<img>` + one context token per 32×32 cell + `</img>`, labeled *Image-n:* when there are several. The negative pass with references is upstream's image-only query: the references alone, no system message and no text.
5. **Sampling.** Forge's flow-matching predictor, with the starting noise scaled by sqrt(tokens / 64), at most 16, as upstream's "resolution" noise does. The **SenseNova** schedule is upstream's grid, the time-shifted linspace from 1 to 0 with the Shift slider's value (3 by default). An edit's starting noise is shuffled in an order drawn from a hash of its reference pictures, so it never matches the noise one of them grew from. CFG is Forge's; upstream's CFG normalization is a post-CFG hook that reads its setting at each step. Conditionings of different lengths never share a batch.
6. **Output.** The samples are the picture, so "decoding" is the identity. Live previews and Forge's approximate decoders are hooked to show the sample itself.

## Self-correction and think mode

- **Self-correction** wraps txt2img's sampling once per batch. After the first picture, the understanding tower reads the picture back as an image block and decodes text greedily up to `<img>` (another picture) or `<|im_end|>` (done); for each revision both prefixes are recomputed from the token history, as ComfyUI does - the positive with the prompt, pictures and critiques, the negative with the input references, the generated pictures and the pending `<img>`. The token history matches ComfyUI's in the CPU tests.
- **Think mode** opens the assistant turn with `<think>`, decodes the reasoning greedily up to `</think>`, appends it to the prompt and reads the prompt again. On the A40, for the same prompt ids, the prefix keys and values match ComfyUI's, and the reasoning reached the same answer as ComfyUI's ([Self-Correction and Think Mode](https://github.com/eduardoabreu81/sensenova-forge-neo/wiki/Self-Correction-and-Think-Mode#think-mode)).

## Parity with ComfyUI

Measured on the A40 with the real bf16 weights: ComfyUI's SenseNova (commit `5f0d863`) and the extension's towers run as plain torch on the same prompt, noise and sigma, at 512×512. Relative L2 error in bf16:

| Case | Tokens | Keys / values, worst layer | Velocity | |
| --- | --- | ---: | ---: | --- |
| Text only | 267 = 267 | 1.4e-2 / 2.1e-2 | **1.6e-3** | passes |
| With a reference picture | prefix 271 = 271 | 2.2e-2 / 3.9e-2 | **1.8e-3** | passes |

The token ids are identical; the remaining differences are of the size expected from different bf16 kernels. The edits made by ComfyUI and by the extension from the same int8 file also match by eye ([Editing and References](https://github.com/eduardoabreu81/sensenova-forge-neo/wiki/Editing-and-References)).

On the A40 the same seed, model and settings gave a byte-for-byte identical picture on a repeat run.

## Safety

- `compat.check()` runs before anything is patched; a missing piece leaves the extension disabled with a list of what is missing.
- Every hook hands non-SenseNova models to the original function; a hook that fails to install disables only its own feature, with a message.
- The embedded model folder is named `sensenova-u1` so that none of Forge Neo's per-model flags (set by words in the model path) turn on, and the engine switches them all off anyway.
- The extension is also tested on the CPU with Forge's pieces replaced, against transcriptions of ComfyUI's and upstream's code.

## Licenses

The extension is AGPL-3.0. The model code is ported from ComfyUI (GPL-3.0) following SenseNova-U1's reference implementation (Apache License 2.0); the system message is upstream's; the tokenizer files are SenseNova's (Apache License 2.0). The SenseNova-U1.6 weights are not part of the extension; SenseNova releases them under the Apache License 2.0. Details in the repository's `NOTICE`.
