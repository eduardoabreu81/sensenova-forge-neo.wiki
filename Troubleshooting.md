# Troubleshooting

The extension explains what is wrong instead of failing silently. Its messages appear in the console and start with `[SenseNova]`. Find yours below.

## At startup

| Console message | What to do |
| --- | --- |
| `[SenseNova] native backend enabled (torch ...)` | All good. |
| `[SenseNova] this Forge Neo is too old or too new for the extension, so it stays disabled (Forge Neo itself keeps working as usual):` followed by a list | Forge Neo lacks something the extension builds on, listed below the message. Nothing was changed. Update Forge Neo (`git pull` on the `neo` branch) and restart. If you are already up to date, a newer Forge Neo may have changed something: [report it](https://github.com/eduardoabreu81/sensenova-forge-neo/issues) with the list. |
| `[SenseNova] failed to enable, the WebUI is unchanged:` followed by an error | The WebUI keeps working without the extension. [Report it](https://github.com/eduardoabreu81/sensenova-forge-neo/issues) with the full console output. |
| `[SenseNova] could not hook self-correction: ...` | Everything else works; only the self-correction setting does nothing. |
| `[SenseNova] could not hook the previews: ...` | Sampling works; only live previews with a decode method other than Full may look wrong. |
| `[SenseNova] could not add the SenseNova scheduler: ...` | The model still works; the preset uses **Simple**, the same shifted curve on Forge's grid. |
| `[SenseNova] could not add its settings: ...` | The defaults apply: the img2img picture is a reference, automatic reference size, no CFG normalization, think mode and self-correction off. |
| `[SenseNova] could not add the SenseNova-U1.6 UI preset: ...` (`the sensenova UI preset` on an older Forge Neo) | Set Euler, SenseNova, 50 steps, CFG 4 by hand. |

## Loading a checkpoint

| Message or symptom | What to do |
| --- | --- |
| `this SenseNova checkpoint has no understanding tower (language_model.*): use a complete checkpoint` | The file holds only the drawing part of the model. Use a complete checkpoint, such as `sensenova_u1.6_8b_mot_int8_convrot.safetensors` ([Models](https://github.com/eduardoabreu81/sensenova-forge-neo/wiki/Models)). |
| `[SenseNova] the checkpoint has its own text encoder and works on pixels: the file selected under VAE / Text Encoder is not used (...)` | Only a warning. Clear **VAE / Text Encoder** to silence it. |
| `[SenseNova] FP8 Native: converted to INT8-ConvRot at load` | Expected with SenseNova's Native FP8 and gpuworks' FP8 files: they are converted when they load, which takes extra time. |
| `SenseNova: <layer> is <n> wide, no ConvRot group divides it` | The file is not a SenseNova-U1.6 8B Native file the extension knows. Use a [tested file](https://github.com/eduardoabreu81/sensenova-forge-neo/wiki/Models). |
| A SenseNova file is treated as another model | The extension recognizes the 8B MoT checkpoints by their tensors (upstream's or ComfyUI's names). Other layouts, such as files that hold only the language model, are not SenseNova checkpoints to it. Check that the console showed `native backend enabled` at startup. |
| gpuworks' FP8 does not appear or does not load | It ships in five shards: merge them into one `.safetensors` file first ([Models](https://github.com/eduardoabreu81/sensenova-forge-neo/wiki/Models#merging-the-gpuworks-shards)). |

## Generating

| Message or symptom | What to do |
| --- | --- |
| Edits look harsh: hard contrast, crunchy sharpening, black and white grain | Update the extension: before version 0.3.0, an edit with the seed and size that had made its picture came out burned ([why](https://github.com/eduardoabreu81/sensenova-forge-neo/wiki/Editing-and-References#why-some-edits-came-out-burned)). |
| `set_shift() takes 2 positional arguments but 4 were given` | Update the extension: version 0.3.0 works with Forge Neo's update of December 13, 2026. |
| The edit ignores the instruction | CFG is probably 1: use 4 for edits. |
| The edit ignores one of the pictures | Check `SenseNova references: N` in the image info; with several pictures, name them *Image-1*, *Image-2*, ... in the prompt. |
| img2img does not start from the picture as with other models | **[SenseNova] Use the img2img picture as a reference image (editing)** is on by default; turn it off for ordinary img2img. |
| `[SenseNova] the prompt has N tokens, more than 8192` | Shorten the prompt. |
| `[SenseNova] self-correction needs batch size 1: these N images are drawn without it` | Set **Batch size** to 1. |
| `[SenseNova] self-correction: hires fix is skipped (it would only redo the last image)` | Expected; hires fix stays on for the next generation. |
| `[SenseNova] self-correction: the prompt's encoding was not found (prompt editing and AND are not supported)` | Remove `[from:to:when]` or `AND` from the prompt for self-correction. |
| Self-correction gives one picture only | The model may end its turn without asking for a revision - in our one test it did. The image info shows `SenseNova self-correction images`. |
| `SenseNova text generation needs language_model.lm_head, which this checkpoint lacks` | Think mode and self-correction need the language model's output layer, which this file does not have. Turn them off or use a complete checkpoint. |
| The picture comes out burned: noisy, over-saturated, almost no detail | Look at the end of the prompt - see [A prompt that ends in a number](#a-prompt-that-ends-in-a-number). |
| Think mode's reasoning repeats `in the upper-right area [x, y, x, y]` until the end | The model's own behavior, in ComfyUI too: after its "Explicit Prompt" step it does not close the think block and runs to the token budget. The picture is still fine. |
| Out of memory | Only a 48 GB card was tested. GGUF Q4_0 used the least memory (12.2 GiB at 2048×2048 once loaded); a smaller output size or smaller references also lower it. |

## A prompt that ends in a number

| Forge Neo, prompt ending in `after 9:15` | ComfyUI, the same prompt | Forge Neo, `after 9:15 in the morning` |
| :---: | :---: | :---: |
| [![A burned clock](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/clock-trailing-number-forge.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/clock-trailing-number-forge.jpg) | [![A clean clock from ComfyUI](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/clock-trailing-number-comfyui.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/clock-trailing-number-comfyui.jpg) | [![A clean clock from Forge Neo](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/clock-plain.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/clock-plain.jpg) |

**Symptom:** the whole picture comes out burned - noisy, over-saturated, with almost no detail - while the same prompt is clean in ComfyUI.

**Cause:** Forge Neo, like A1111 (the weights of its composable `AND` prompts), reads a prompt that **ends in `:` and a number** as *text:weight*. *"A wall clock showing the time three hours and forty minutes after 9:15"* reached the model as *"... after 9"* with weight 15, which multiplies the guidance about fifteen times (CFG 4 acts like about 60), and the `:15` is cut from the text. This is Forge Neo's prompt syntax and affects **every model**, not only SenseNova; ComfyUI has no such syntax.

**Fix:** don't end the prompt with `:<number>` - a time like `9:15`, a ratio like `16:9`. Add words after it: *"after 9:15 in the morning"*, *"9:15 am"*.

## Still stuck?

[Open an issue](https://github.com/eduardoabreu81/sensenova-forge-neo/issues) with the full console output, your Forge Neo version (shown at the bottom of the page), the checkpoint file name and the settings of the generation.
