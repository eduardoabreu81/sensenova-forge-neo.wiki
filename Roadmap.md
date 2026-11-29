# Roadmap and current limits

**Work in progress.** This is a working extension, not complete support for every SenseNova-U1.6 file or ComfyUI workflow. The plans below are not promises or dates.

## Works now (0.1.0)

Everything here was generated on one NVIDIA A40 (48 GB), Forge Neo `neo-2.33`.

- **Text to image** with upstream's settings, from 1024×1024 to about 4 MP, on Forge Neo's own loader, samplers and memory management
- **Editing** from the img2img picture and ImageStitch's pictures (one and two references tested), clean at about 4 MP
- **Six checkpoint formats:** bf16 and int8 ConvRot (Comfy-Org), Native INT8 and Native FP8 (SenseNova), FP8 (gpuworks, after merging its shards), GGUF Q4_0 (SenseNova)
- **Turbo LoRAs:** 8-step (Comfy-Org) and 4-step (SenseNova), with the int8 checkpoint
- **sensenova** UI preset and **SenseNova** schedule
- **CFG normalization** setting (upstream's `cfg_norm`)
- **Think mode**: tested on one reasoning prompt, matching ComfyUI
- **Parity with ComfyUI** on the real weights, and byte-identical repeats

## Experimental

- **Self-correction:** runs end to end; in its one test the model did not ask for a revision, so its effect is not documented yet


## Known limits

- **Edits at 1024×1024 come out over-contrasted** - the model's behavior, in ComfyUI too. Edit at about 4 MP
- **Hard poses** such as a curled-up animal can come out as a ball of fur, in every format
- **Small extra text** on a busy design can come out scrambled at 50 steps
- **gpuworks' FP8** must be merged into one file before Forge Neo can load it
- **FP8 files** take longer to load, since they are converted to INT8 ConvRot then
- **Self-correction:** txt2img only, batch size 1, no hires fix, no prompt editing or `AND`
- **Think mode** runs to its token budget, repeating a line after its last step (the model does this in ComfyUI too)
- **A prompt that ends in `:<number>`** is read by Forge Neo as a weight, for every model - add words after the number

## Not tested yet

- Cards with less than 48 GB, and system RAM use
- GGUF Q6_K and Q8_0, SenseNova's Native BF16 file and other conversions
- The turbo LoRAs with formats other than int8, for editing, or with other LoRAs; any other LoRA
- More than two reference pictures
- Hires fix, batch size above 1 and the live preview on the GPU
- Self-correction on more prompts; think mode on more prompts and with smaller token budgets

## Ideas

- Document self-correction with real results
- Test smaller cards and the other GGUF levels
- A way to load gpuworks' sharded FP8 without merging it by hand
