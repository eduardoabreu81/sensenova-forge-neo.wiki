# SenseNova-U1.6 for Forge Neo

Generate and edit pictures with [SenseNova-U1.6](https://huggingface.co/sensenova/SenseNova-U1.6-8B-MoT) inside [Forge Neo](https://github.com/Haoming02/sd-webui-forge-classic/tree/neo) or [reForge](https://github.com/Panchovix/stable-diffusion-webui-reForge). You use the same checkpoint selector, prompt box and **Generate** button as for any other model. SenseNova-U1.6 draws **directly in pixels**, so one checkpoint file is the whole model: no text encoder and no VAE to pick.

[![A red fox standing in fresh snow at dawn, looking at the camera](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/fox-standing-int8.jpg)](https://github.com/eduardoabreu81/sensenova-forge-neo/wiki/Format-Comparisons)

*The standing fox, int8 ConvRot checkpoint, 2048×2048, 50 steps, 90 s on an A40. The same prompt and seed in six checkpoint formats are in [Format Comparisons](https://github.com/eduardoabreu81/sensenova-forge-neo/wiki/Format-Comparisons).*

| | | |
| --- | --- | --- |
| [![MIDNIGHT JAZZ poster with the 8-step LoRA](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/poster-turbo-8-step.jpg)](https://github.com/eduardoabreu81/sensenova-forge-neo/wiki/Turbo-LoRAs) | [![The fisherman holding the mug from a second reference picture](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/edit-fisherman-mug-2048.jpg)](https://github.com/eduardoabreu81/sensenova-forge-neo/wiki/Editing-and-References) | [![A wooden shop sign that reads OPEN DAILY 9-5](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/sign-open-daily.jpg)](https://github.com/eduardoabreu81/sensenova-forge-neo/wiki/Writing-Prompts) |
| 8-step turbo LoRA | Two reference pictures, 2048×2048 | Exact text, 1024×1024 |

> [!IMPORTANT]
> **Version 0.3.0.** Checked on one NVIDIA A40 (48 GB) with Forge Neo 2.34 and reForge (commit `fc0ba096`). Cards with less memory were not tested.

## What it does

- **Text to image** at upstream's settings (Euler, 50 steps, CFG 4, Shift 3), from 1024×1024 to about 4 megapixels.
- **Editing with reference pictures:** the img2img picture and the pictures of Forge's **ImageStitch Integrated** go into the prompt as *Image-1*, *Image-2*, ... ([Editing and References](https://github.com/eduardoabreu81/sensenova-forge-neo/wiki/Editing-and-References)).
- **Six checkpoint formats:** Comfy-Org's bf16 and int8 ConvRot, SenseNova's Native INT8, Native FP8 and GGUF Q4_0, and gpuworks' FP8 ([Models](https://github.com/eduardoabreu81/sensenova-forge-neo/wiki/Models)).
- **Turbo LoRAs:** 8 and 4 steps at CFG 1 ([Turbo LoRAs](https://github.com/eduardoabreu81/sensenova-forge-neo/wiki/Turbo-LoRAs)).
- **Upstream's options:** CFG normalization, think mode and self-correction ([Settings and Controls](https://github.com/eduardoabreu81/sensenova-forge-neo/wiki/Settings-and-Controls), [Self-Correction and Think Mode](https://github.com/eduardoabreu81/sensenova-forge-neo/wiki/Self-Correction-and-Think-Mode)); self-correction is experimental.
- **reForge:** editing with up to three pictures, think mode, the SenseNova schedule type and CFG normalization work there too; self-correction is Forge Neo only ([how](https://github.com/eduardoabreu81/sensenova-forge-neo#-reforge)).
- **Native Forge:** Forge Neo's own loader, samplers, memory management, LoRAs and presets. No separate program, no new tab, no extra Python packages, no Forge file changed. Checked against ComfyUI's implementation with the same weights.

## Where to start

| | |
| --- | --- |
| New here | [Getting Started](https://github.com/eduardoabreu81/sensenova-forge-neo/wiki/Getting-Started), then [Writing Prompts](https://github.com/eduardoabreu81/sensenova-forge-neo/wiki/Writing-Prompts) |
| Which file to download | The [Overview](https://github.com/eduardoabreu81/sensenova-forge-neo/wiki/Overview) rates every tested option from 1 to 5; [Models](https://github.com/eduardoabreu81/sensenova-forge-neo/wiki/Models) lists every file |
| Editing a picture | [Editing and References](https://github.com/eduardoabreu81/sensenova-forge-neo/wiki/Editing-and-References) |
| See what it can do | [Examples](https://github.com/eduardoabreu81/sensenova-forge-neo/wiki/Examples), what went wrong in [Bloopers](https://github.com/eduardoabreu81/sensenova-forge-neo/wiki/Bloopers), and every test picture in [All Generations](https://github.com/eduardoabreu81/sensenova-forge-neo/wiki/All-Generations) |
| Something went wrong | [Troubleshooting](https://github.com/eduardoabreu81/sensenova-forge-neo/wiki/Troubleshooting) |
| What changed in each version | [Changelog](https://github.com/eduardoabreu81/sensenova-forge-neo/wiki/Changelog) |

## What to expect

On an A40 with the int8 file, a 1024×1024 picture takes about 26 s and a 2048×2048 picture about 80-90 s at 50 steps, once the model is loaded; the 4-step LoRA made a 2048×2048 poster in 11 s. The int8 file peaked at 17-25 GiB of GPU memory, the GGUF Q4_0 file at 12-19 GiB, the bf16 file at about 36 GiB ([Performance and Memory](https://github.com/eduardoabreu81/sensenova-forge-neo/wiki/Performance-and-Memory)).

[Repository and README](https://github.com/eduardoabreu81/sensenova-forge-neo) · [Report a problem or suggest a feature](https://github.com/eduardoabreu81/sensenova-forge-neo/issues)
