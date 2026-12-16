# Getting started

This guide takes you from a working Forge Neo to your first SenseNova-U1.6 picture. On reForge, follow the README's [reForge](https://github.com/eduardoabreu81/sensenova-forge-neo#-reforge) section.

## Requirements

| | |
| --- | --- |
| **Forge Neo** | The `neo` branch. Tested on `neo-2.33` (commit `6d5aa3bc`) with Torch 2.14 and CUDA 13.0. The extension checks Forge Neo at startup and stays disabled, with a message, if something it needs is missing. |
| **Disk** | 17.6 GB for the recommended int8 checkpoint (12.3 GB for GGUF Q4_0, 35.1 GB for bf16), plus about 1.6 GB for both turbo LoRAs. |
| **GPU** | Tested only on an NVIDIA A40 (48 GB). With the int8 file the peak GPU memory was 17-25 GiB; with GGUF Q4_0, 12-19 GiB. **We have not tested cards with less memory**, so we cannot say yet what runs on 24, 16 or 12 GB. |
| **System RAM** | Not measured in the test session. |

> [!NOTE]
> The extension adds no Python packages to Forge Neo and changes no Forge Neo file.

## Install the extension

1. In Forge Neo, open **Extensions → Install from URL**.
2. Paste `https://github.com/eduardoabreu81/sensenova-forge-neo` and click **Install**.
3. Restart Forge Neo.
4. The console should show `[SenseNova] native backend enabled (torch ...)`. If it shows another `[SenseNova]` message, see [Troubleshooting](https://github.com/eduardoabreu81/sensenova-forge-neo/wiki/Troubleshooting).

## Download a checkpoint

Put **one** checkpoint in `models/Stable-diffusion` (a subfolder is fine). The recommended one is Comfy-Org's [`sensenova_u1.6_8b_mot_int8_convrot.safetensors`](https://huggingface.co/Comfy-Org/SenseNova-U1/blob/main/checkpoints/sensenova_u1.6_8b_mot_int8_convrot.safetensors) (17.6 GB). Every tested file is in [Models](https://github.com/eduardoabreu81/sensenova-forge-neo/wiki/Models).

That is all: the checkpoint holds both towers of the model and SenseNova draws in pixels, so **nothing goes under VAE / Text Encoder**. If something from another model is still selected there, it is ignored and the console says so.

## Your first picture

1. Pick the **SenseNova-U1.6** UI preset (**sensenova** on an older Forge Neo) at the top. It sets **Euler**, the **SenseNova** schedule, **50 steps**, **CFG 4** and **Shift 3**, upstream's settings.
2. Pick the checkpoint.
3. Set **Width** and **Height** to 1024 for a quick first test (about 26 s on an A40 once the model is loaded), or 2048 for upstream's size (80-90 s).
4. Write a prompt, for example:

```text
A red fox standing in fresh snow at dawn, looking at the camera, full body visible, soft golden backlight, shallow depth of field, wildlife photography.
```

5. Leave the negative prompt empty and click **Generate**.

The first generation also loads the checkpoint, so it takes longer. With seed 42 at 2048×2048 you should get a picture like the one on the [Home](https://github.com/eduardoabreu81/sensenova-forge-neo/wiki) page.

## Next steps

- Faster pictures: the [Turbo LoRAs](https://github.com/eduardoabreu81/sensenova-forge-neo/wiki/Turbo-LoRAs), 8 steps at CFG 1.
- Change a picture: [Editing and References](https://github.com/eduardoabreu81/sensenova-forge-neo/wiki/Editing-and-References).
- What every setting does: [Settings and Controls](https://github.com/eduardoabreu81/sensenova-forge-neo/wiki/Settings-and-Controls).
- How to phrase prompts: [Writing Prompts](https://github.com/eduardoabreu81/sensenova-forge-neo/wiki/Writing-Prompts).

## Uninstalling

First switch the UI preset away from **SenseNova-U1.6** (**sensenova** on an older Forge Neo), since the preset is added by the extension. Then delete the `sensenova-forge-neo` folder from `extensions` (or disable it in **Extensions**) and restart. Forge Neo is exactly as it was.
