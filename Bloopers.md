# Bloopers

Not every picture comes out right. These went wrong while we tested the extension, and each one taught us something. They are here so you can recognize the problem and avoid it.

Every picture was made inside Forge Neo on one NVIDIA A40 (48 GB) with version 0.1.0; click one to open it. Every other picture, good or bad, is in [All Generations](https://github.com/eduardoabreu81/sensenova-forge-neo/wiki/All-Generations).

## Contents

- [The clock that burned](#the-clock-that-burned)
- [The fox that curled into a ball](#the-fox-that-curled-into-a-ball)
- [Cooked edits](#cooked-edits)
- [CFG 1 forgets the edit](#cfg-1-forgets-the-edit)
- [The mug that turned blue](#the-mug-that-turned-blue)
- [A second pass makes it worse](#a-second-pass-makes-it-worse)
- [Fingers at 4 steps](#fingers-at-4-steps)
- [The small print on the poster](#the-small-print-on-the-poster)

## The clock that burned

| Forge Neo, think mode on | Forge Neo, think mode off | ComfyUI, same prompt |
| :---: | :---: | :---: |
| [![A burned clock, think mode on](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/clock-think-trailing-number.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/clock-think-trailing-number.jpg) | [![A burned clock, think mode off](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/clock-trailing-number-forge.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/clock-trailing-number-forge.jpg) | [![A clean clock from ComfyUI](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/clock-trailing-number-comfyui.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/clock-trailing-number-comfyui.jpg) |

**What went wrong:** the first think-mode test asked for *"A wall clock showing the time three hours and forty minutes after 9:15"*. The picture came out burned - noise, harsh colors, almost no detail - with think mode on and with it off, and the reasoning worked out 9:00 + 3:40 = 12:40. ComfyUI made a clean clock from the same prompt.

**Why:** not the model, not think mode, not the extension: Forge Neo, like A1111, reads a prompt that **ends in `:` and a number** as *text:weight* (the weights of its composable `AND` prompts). The model got *"... after 9"* with weight 15 - guidance about fifteen times stronger, like CFG 60 - and never saw the `:15`, so the reasoning started from 9 o'clock. The prompt ids dumped from Forge showed the cut.

**How to avoid it:** never end a prompt with `:<number>` - a time like `9:15`, a ratio like `16:9`, in any model. Add words after it. *"... after 9:15 in the morning"* gave a clean clock with and without think mode, and the reasoning worked out 12:55, as ComfyUI's does ([Self-Correction and Think Mode](https://github.com/eduardoabreu81/sensenova-forge-neo/wiki/Self-Correction-and-Think-Mode#think-mode)).

| Model | Size | Steps | CFG | Seed | Time |
| --- | --- | ---: | ---: | ---: | ---: |
| int8 ConvRot | 1024×1024 | 50 | 4 | 42 | 135 s (think on), 27 s (think off) |

<details>
<summary>Prompt</summary>

```text
A wall clock showing the time three hours and forty minutes after 9:15
```

</details>

---

## The fox that curled into a ball

| int8 ConvRot | GGUF Q4_0 | bf16 |
| :---: | :---: | :---: |
| [![Curled fox, int8](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/fox-curled-int8.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/fox-curled-int8.jpg) | [![Curled fox, GGUF](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/fox-curled-gguf-q4-0.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/fox-curled-gguf-q4-0.jpg) | [![Curled fox, bf16](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/fox-curled-bf16.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/fox-curled-bf16.jpg) |

**What went wrong:** asked for a fox curled up in the snow, the model drew a fox head on a ring of fur - no legs, no body you could follow, the tail and the back melted together. It happened in all six checkpoint formats.

**Why:** it is the model with this prompt, not the format or the extension: ComfyUI drew the same kind of fox. A curled-up animal is a hard pose to read - most of the body is hidden.

**How to avoid it:** describe poses where the anatomy is visible. The same scene with *"A red fox standing ..., full body visible"* came out right in every format ([Format Comparisons](https://github.com/eduardoabreu81/sensenova-forge-neo/wiki/Format-Comparisons#standing-fox)).

| Model | Size | Steps | CFG | Seed |
| --- | --- | ---: | ---: | ---: |
| all six formats | 2048×2048 | 50 | 4 | 42 |

<details>
<summary>Prompt</summary>

```text
A red fox curled up in fresh snow at dawn, soft golden backlight, shallow depth of field.
```

</details>

---

## Cooked edits

| 1024×1024 | 2048×2048 |
| :---: | :---: |
| [![Over-contrasted mug edit](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/edit-mug-1024.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/edit-mug-1024.jpg) | [![Clean mug edit](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/edit-mug-2048.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/edit-mug-2048.jpg) |
| [![Over-contrasted two-reference edit](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/edit-fisherman-mug-1024.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/edit-fisherman-mug-1024.jpg) | [![Clean two-reference edit](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/edit-fisherman-mug-2048.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/edit-fisherman-mug-2048.jpg) |

**What went wrong:** the edits were made - the mug turned red, the fisherman got the mug - but at 1024×1024 the whole picture came out "cooked": harsh contrast, crunchy sharpening, saturated colors, the fisherman's face covered in hard lines.

**Why:** not the size, as this page used to say, but the **seed**. The mug and the fisherman had been made with seed 42 at 1024×1024, and these edits used seed 42 at 1024×1024 again: each one started from the very noise its picture had grown from, and the model exaggerated the match. At 2048×2048 the noise is another, so those came out clean. ComfyUI, with the same seed, cooked the edit too.

**What did not help:** references at 1 MP, CFG 2.5, CFG 1, CFG normalization `global` and `channel`, and a plain img2img pass over the result. All of them kept the seed.

**How to avoid it:** update to version 0.3.0, which shuffles the starting noise of every edit: any seed works. See [Why some edits came out burned](https://github.com/eduardoabreu81/sensenova-forge-neo/wiki/Editing-and-References#why-some-edits-came-out-burned).

| Model | Steps | CFG | Seed | Denoising |
| --- | ---: | ---: | ---: | ---: |
| int8 ConvRot | 50 | 4 | 42 | 1 |

<details>
<summary>Prompts</summary>

```text
Make the mug glossy red and add a thin wisp of steam rising from it, keep everything else
```

```text
Put the mug from Image-2 in the hands of the fisherman in Image-1
```

</details>

---

## CFG 1 forgets the edit

[![The fisherman without the mug](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/edit-fisherman-mug-1024-cfg-1.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/edit-fisherman-mug-1024-cfg-1.jpg)

**What went wrong:** trying to tame the over-contrast, CFG was set to 1. The fisherman came back with his hands out of the picture and no mug - the edit was ignored, and the contrast stayed harsh.

**Why:** probably because CFG 1 drops the negative pass, so nothing pushes the picture toward the instruction; the result is close to the first reference.

**How to avoid it:** keep CFG at 4 for edits (upstream's). CFG 1 is for the turbo LoRAs.

---

## The mug that turned blue

[![The fisherman holding a blue mug](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/edit-fisherman-mug-1024-cfg-2-5.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/edit-fisherman-mug-1024-cfg-2-5.jpg)

**What went wrong:** at CFG 2.5 the fisherman holds a blue patterned mug instead of the white one of Image-2.

**Why:** not settled. The image info of this run records `SenseNova references: 1`, while the other runs of this edit record 2 - so the mug picture probably did not reach the model in this run, and the model invented a mug. This run says nothing reliable about CFG 2.5.

**How to avoid it:** after an edit with several pictures, check `SenseNova references` in the image info.

---

## A second pass makes it worse

[![The fisherman edit after an img2img pass, even harsher](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/edit-fisherman-mug-img2img-refine.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/edit-fisherman-mug-img2img-refine.jpg)

**What went wrong:** the cooked 1024×1024 edit was put through plain img2img (reference setting off, denoising strength 0.35, CFG 1, a descriptive prompt) to smooth it. It came out harsher still, almost a poster effect.

**Why:** likely because img2img at 0.35 keeps most of the picture it starts from, over-contrast included.

**How to avoid it:** make the edit again instead of repairing it; since version 0.3.0 it comes out clean.

<details>
<summary>Prompt</summary>

```text
Portrait of an elderly fisherman with a white beard in a yellow raincoat holding a white mug, soft window light, natural photo
```

</details>

---

## Fingers at 4 steps

| 50 steps | 4-step LoRA |
| :---: | :---: |
| [![Ring portrait, 50 steps](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/ring-50-steps.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/ring-50-steps.jpg) | [![Ring portrait, 4-step LoRA](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/ring-turbo-4-step.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/ring-turbo-4-step.jpg) |

**What went wrong:** with the 4-step LoRA some of the clasped fingers merge into each other, and the woman no longer looks at the ring.

**Why:** likely the price of 4 steps; both distilled LoRAs also followed this prompt less closely than 50 steps.

**How to avoid it:** use the 8-step LoRA when hands matter - correct hands in 21 s ([Turbo LoRAs](https://github.com/eduardoabreu81/sensenova-forge-neo/wiki/Turbo-LoRAs)).

---

## The small print on the poster

[![The MIDNIGHT JAZZ poster at 50 steps](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/poster-int8.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/poster-int8.jpg)

**What went wrong:** the title and date are right, but the model added two lines of small text under the date that read as nonsense. Look closely, too: the saxophonist plays one saxophone and holds a second one.

**Why:** the prompt asked only for the title and the date; the model filled the poster with text of its own, and that small text came out scrambled.

**How to avoid it:** the turbo LoRAs left the extra lines out. Not tried on the poster yet: saying what text there should be and adding *no other text*, which the [shop sign](https://github.com/eduardoabreu81/sensenova-forge-neo/wiki/Examples#shop-sign) prompt did, with only its own text in the picture.

<details>
<summary>Prompt</summary>

```text
Create a concert poster with the exact title MIDNIGHT JAZZ and the date May 12.
```

</details>
