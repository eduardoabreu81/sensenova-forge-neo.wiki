# Changelog

See also the [releases](https://github.com/eduardoabreu81/sensenova-forge-neo/releases).

## v0.3.1 - Off reForge's Verified List

- **Off reForge's list of verified scripts** - the extension no longer adds itself to it, so reForge decides which scripts it has verified. reForge's notice about scripts not verified with a model family may name this extension again

## v0.3.0 - reForge, And Edits With Any Seed

- **Runs on reForge** - on [reForge](https://github.com/Panchovix/stable-diffusion-webui-reForge) (Panchovix, Gradio 6) the extension adds what its own SenseNova lacks: editing with up to three reference pictures, think mode, the SenseNova schedule type, CFG normalization and upstream's steps and CFG. Self-correction works on Forge Neo only
- **Generates again on current Forge Neo** - since its update of December 13, 2026, every SenseNova generation stopped with an error about `set_shift()`
- **Edits no longer come out burned** - editing a picture with the seed and size that made it gave harsh contrast and black and white grain. The cause was the repeated seed, not the 1024x1024 size the README blamed. Edits with the same seed and settings as before come out different; text-to-image pictures stay the same

## v0.2.0 - Forge Neo's New Presets

- **Works with Forge Neo's new UI presets** - after Forge Neo's [presets update](https://github.com/Haoming02/sd-webui-forge-classic/pull/1680) the extension stayed disabled; it now loads on the new Forge Neo and on older ones. The preset is now called **SenseNova-U1.6** and shows in Forge's **Preset Editor** (Settings > System), where you can change it
- **Suggestions for Model Profiles** - with [Model Profiles](https://github.com/eduardoabreu81/sd-model-profiles-neo) installed, the README's setups are suggested: **Upstream** (Euler, SenseNova, 50 steps, CFG 4) and the **8-step** and **4-step LoRA** (CFG 1), all with Shift 3 at 2048x2048

## v0.1.0 - First Release

- **SenseNova-U1.6 in Forge Neo** - text-to-image and image editing, on Forge Neo's own loader, samplers and memory management
- **Six checkpoint formats** - Comfy-Org's bf16 and int8 ConvRot, SenseNova's official Native INT8 and Native FP8, gpuworks' FP8 and SenseNova's official GGUF Q4_0; the FP8 files are converted to INT8 ConvRot when they load
- **Editing with reference pictures** - the img2img picture and the pictures of Forge's **ImageStitch Integrated** go into the prompt as *Image-1*, *Image-2*, ...
- **Turbo LoRAs** - the 8-step and 4-step LoRAs work as plain `<lora:...>` tags, at CFG 1
- **SenseNova-U1.6** UI preset and **SenseNova** schedule - upstream's sampling (Euler, 50 steps, CFG 4, Shift 3), ready to generate
- **Upstream's CFG normalization** (`none` / `global` / `channel`) as a setting
- **Think mode** - the model reasons about the prompt in text before drawing, as upstream's think mode does
- **Self-correction** (the model critiques its picture and redraws it) - experimental, see below
- **Checked against ComfyUI** - with the same weights and prompt, the predicted velocity differs by about 1.6e-3 (relative error, bf16)
