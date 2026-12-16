# Settings and controls

SenseNova uses Forge Neo's ordinary controls - txt2img, img2img, the sampler and schedule, Steps, CFG, Width and Height, Seed, LoRAs - plus a page of its own under **Settings**. There is no extra panel or tab. This page describes Forge Neo; what differs on reForge is in the README's [reForge](https://github.com/eduardoabreu81/sensenova-forge-neo#-reforge) section.

## The SenseNova-U1.6 preset

Pick **SenseNova-U1.6** (**sensenova** on an older Forge Neo) among the UI presets at the top of Forge Neo. It sets upstream's sampling (`examples/t2i` and `examples/editing` of SenseNova-U1):

| Control | Value |
| --- | --- |
| Sampler | Euler |
| Schedule type | SenseNova |
| Steps | 50 |
| CFG | 4 |
| Shift | 3 |

The preset shows Forge's **Shift** slider, which the extension applies to the model's flow schedule each generation. The preset is registered through Forge Neo's own preset mechanism, like every other preset.

### The SenseNova schedule

The extension adds a **SenseNova** schedule: upstream's grid of steps - evenly spaced from 1 to 0, then time-shifted by Shift - ending exactly at 0. If it could not be added, the preset falls back to **Simple**, which gives the same shifted curve on Forge's 1000-step grid. All tests used SenseNova.

### Starting noise

As upstream does, the starting noise is stronger the larger the picture: it is scaled by the square root of (image tokens / 64), at most 16, for txt2img and img2img alike. Nothing to set. The starting noise of an edit is also shuffled, so that the seed that made a picture can edit it ([why](https://github.com/eduardoabreu81/sensenova-forge-neo/wiki/Editing-and-References#why-some-edits-came-out-burned)).

## Main controls

| Control | What it does with SenseNova |
| --- | --- |
| **Width / Height** | The output size. Sides are on a 32-pixel grid (one image token is 32×32 pixels). Upstream generates at about 4 MP (2048×2048); 1024×1024 was clean for text-to-image. Edits were clean at both. |
| **CFG** | 4 by default. 1 turns the negative pass off - use it with the turbo LoRAs. |
| **Negative prompt** | Empty is upstream's default: the negative pass then uses upstream's empty query. A typed negative prompt is encoded in the same chat template as the positive one, as ComfyUI does. **With reference pictures the negative text is not used** - the negative pass is the reference pictures alone, as upstream does. |
| **Seed** | Same seed, model and settings give the same picture: on the A40 a third run of the same poster was byte for byte the first. |
| **Denoising strength** (img2img) | 1 for an edit, as upstream's. Below 1, with the reference setting on, the picture is both the starting point and a reference; with it off, it is ordinary img2img. |
| **ImageStitch Integrated** | Extra reference pictures for editing: *Image-2*, *Image-3*, ... |
| **LoRAs** | `<lora:name:weight>` in the prompt or the LoRA tab, as for any model. The two turbo LoRAs were tested ([Turbo LoRAs](https://github.com/eduardoabreu81/sensenova-forge-neo/wiki/Turbo-LoRAs)); no other LoRA has been tried. |
| **VAE / Text Encoder** | Not used. The checkpoint holds the whole model; a file left selected there is ignored with a warning in the console. |
| **Prompt token counter** | Counts the prompt's tokens out of 8192. A longer prompt still runs, with a warning in the console. |

Not tested on the GPU: **hires fix**, **batch size above 1** and the **live preview**. In the code, hires fix's latent upscale resizes the picture itself (pixel space), and the live preview shows the sample directly, since the samples are the picture.

## Settings → Stable Diffusion → SenseNova

All options start with `[SenseNova]`. Changing any of them clears Forge's prompt cache, so the next generation re-reads the prompt.

| Option | Default | What it does |
| --- | --- | --- |
| **Use the img2img picture as a reference image (editing)** | On | The img2img picture goes into the prompt as the edit's reference, before ImageStitch's pictures. Off = ordinary img2img. |
| **Size of each reference image (megapixels)** | 0 | 0 = upstream's: about 4 MP each for one or two pictures, 8 MP shared by more (at least 0.25 MP each). A number sets the size of each reference, from 0.25 to 16. Smaller is faster and lighter. |
| **CFG normalization** | none | Upstream's `cfg_norm`: `none` (upstream's default), `global` (one scale per picture) or `channel` (one per 32×32 token). See below. |
| **Think mode** | Off | The model reasons about the prompt in text, then draws; slower (136 s instead of 29 s at 1024×1024). See [Self-Correction and Think Mode](https://github.com/eduardoabreu81/sensenova-forge-neo/wiki/Self-Correction-and-Think-Mode#think-mode). |
| **Think mode: most tokens of reasoning** | 1024 | Upstream's default; 64 to 4096. In our test the model used the whole budget. |
| **Self-correction (txt2img)** | Off | Experimental: the model critiques its picture and draws a revision, until satisfied. |
| **Self-correction: most images per generation** | 5 | The first picture and its revisions, 2 to 10; ComfyUI's template loops 5 times. |
| **Self-correction: also save the images it revised** | On | Saved beside the final picture with `-sc1`, `-sc2`, ... in the file name. |

### CFG normalization

After classifier-free guidance, the guided step is scaled down wherever it grew longer than the plain conditional step - by the ratio of the two, never above 1. `global` takes one ratio for the whole picture, `channel` one per 32×32-pixel token. Upstream offers it to keep CFG from overcooking contrast and detail, which shows most in edits smaller than their references.

In our tests the edits came out clean without it; it is there for experimenting. It does nothing at CFG 1.

## What the image info records

| Field | When |
| --- | --- |
| `Schedule type: SenseNova`, `Shift: 3.0` | Always, with the values used |
| `SenseNova references: N` | When reference pictures were read with the prompt |
| `SenseNova self-correction images: N` | Self-correction on: how many pictures it drew |
| `SenseNova self-correction: ...` | Self-correction on: the model's critiques, on one line |
| `SenseNova thinking: ...` | Think mode on: the reasoning text |
