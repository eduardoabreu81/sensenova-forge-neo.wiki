# Examples

The best pictures from the tests, with their full settings and what they show. Every picture was made inside Forge Neo on one NVIDIA A40 (48 GB) with version 0.1.0; click a picture to open it (previews are reduced to 900 pixels). Everything else, good or bad, is in [All Generations](https://github.com/eduardoabreu81/sensenova-forge-neo/wiki/All-Generations); what went wrong is in [Bloopers](https://github.com/eduardoabreu81/sensenova-forge-neo/wiki/Bloopers).

Unless noted: Euler, SenseNova schedule, Shift 3, seed 42, empty negative prompt.

## Contents

- [Red fox in the snow](#red-fox-in-the-snow)
- [Shop sign](#shop-sign)
- [Product photo and portrait](#product-photo-and-portrait)
- [Concert poster in 8 steps](#concert-poster-in-8-steps)
- [Editorial portrait with a ring](#editorial-portrait-with-a-ring)
- [Edit: a glossy red mug](#edit-a-glossy-red-mug)
- [Edit: two references](#edit-two-references)
- [Edit: a poster on a snowy street](#edit-a-poster-on-a-snowy-street)

## Red fox in the snow

[![A red fox standing in fresh snow at dawn, looking at the camera](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/fox-standing-bf16.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/fox-standing-bf16.jpg)

| Model | Size | Steps | CFG | Time | Peak |
| --- | --- | ---: | ---: | ---: | ---: |
| bf16 (Comfy-Org) | 2048×2048 | 50 | 4 | 219 s (loading included) | 35.9 GiB |

Backlit fur, the white chest and the black legs all correct, the snow and the bare twigs sharp in front and soft behind. The same prompt and seed came out with the same pose in all six checkpoint formats ([Format Comparisons](https://github.com/eduardoabreu81/sensenova-forge-neo/wiki/Format-Comparisons#standing-fox)).

<details>
<summary>Prompt</summary>

```text
A red fox standing in fresh snow at dawn, looking at the camera, full body visible, soft golden backlight, shallow depth of field, wildlife photography.
```

</details>

## Shop sign

[![A wooden shop sign that reads OPEN DAILY 9-5](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/sign-open-daily.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/sign-open-daily.jpg)

| Model | Size | Steps | CFG | Time | Peak |
| --- | --- | ---: | ---: | ---: | ---: |
| int8 ConvRot | 1024×1024 | 50 | 4 | 26 s | 17.2 GiB |

The exact text, in the asked style, and nothing else written on it - the prompt said *no other text*.

<details>
<summary>Prompt</summary>

```text
A wooden shop sign that reads OPEN DAILY 9-5 in clean black letters on white paint, no other text.
```

</details>

## Product photo and portrait

| | |
| :---: | :---: |
| [![A white ceramic coffee mug on a light oak table](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/mug.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/mug.jpg) | [![Studio portrait of an elderly fisherman](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/fisherman.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/fisherman.jpg) |

| Model | Size | Steps | CFG | Time | Peak |
| --- | --- | ---: | ---: | ---: | ---: |
| int8 ConvRot | 1024×1024 | 50 | 4 | 89 s / 26 s | 17.2 GiB |

Clean at 1024×1024, a quarter of upstream's size. Both pictures are also the references of the [two-reference edit](#edit-two-references).

<details>
<summary>Prompts</summary>

```text
A white ceramic coffee mug on a light oak table next to a window, soft morning light, product photography.
```

```text
Studio portrait of an elderly fisherman with a white beard and a yellow raincoat, soft window light, 85mm lens.
```

</details>

## Concert poster in 8 steps

[![MIDNIGHT JAZZ poster made with the 8-step LoRA](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/poster-turbo-8-step.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/poster-turbo-8-step.jpg)

| Model | LoRA | Size | Steps | CFG | Time | Peak |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| int8 ConvRot | 8-step (Comfy-Org), weight 1 | 2048×2048 | 8 | 1 | 86 s (applying the LoRA included) | 19.3 GiB |

Title, date, frame and city skyline, without the scrambled small text the 50-step picture added. The 4-step LoRA made a clean poster too, in 11 s ([Turbo LoRAs](https://github.com/eduardoabreu81/sensenova-forge-neo/wiki/Turbo-LoRAs)).

<details>
<summary>Prompt</summary>

```text
Create a concert poster with the exact title MIDNIGHT JAZZ and the date May 12. <lora:sensenova_u1.6_8b_mot_8step_lora_bf16:1>
```

</details>

## Editorial portrait with a ring

[![A young woman gazing at the diamond ring on her raised hand](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/ring-50-steps.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/ring-50-steps.jpg)

| Model | Size | Steps | CFG | Time | Peak |
| --- | --- | ---: | ---: | ---: | ---: |
| int8 ConvRot | 1536×2048 | 50 | 4 | 100 s | 17.9 GiB |

A portrait format, a correct hand with five fingers, and the gaze on the ring as asked. With the 8-step LoRA the hands stay right in 21 s, but she no longer looks at the ring ([Turbo LoRAs](https://github.com/eduardoabreu81/sensenova-forge-neo/wiki/Turbo-LoRAs#hands-and-the-ring)).

<details>
<summary>Prompt</summary>

```text
Fashion editorial photo of a young woman posing as a model, gazing at the sparkling diamond wedding ring on her left hand, raised near her face, elegant hands with natural fingers, soft studio light, 85mm lens, high detail.
```

</details>

## Edit: a glossy red mug

| Reference | Result |
| :---: | :---: |
| [![The white mug](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/mug.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/mug.jpg) | [![The mug made glossy red with steam](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/edit-mug-2048.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/edit-mug-2048.jpg) |

| Model | Size | Steps | CFG | Denoising | Time | Peak |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| int8 ConvRot | 2048×2048 | 50 | 4 | 1 | 197 s | 25.1 GiB |

The mug turns glossy red with a wisp of steam; the window, the plant and the table are kept. ComfyUI gives the same picture at this size. At 1024×1024 the same edit comes out over-contrasted, in ComfyUI too ([Editing and References](https://github.com/eduardoabreu81/sensenova-forge-neo/wiki/Editing-and-References)).

<details>
<summary>Prompt</summary>

```text
Make the mug glossy red and add a thin wisp of steam rising from it, keep everything else
```

</details>

## Edit: two references

| Image-1 (img2img) | Image-2 (ImageStitch) | Result |
| :---: | :---: | :---: |
| [![The fisherman](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/fisherman.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/fisherman.jpg) | [![The mug](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/mug.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/mug.jpg) | [![The fisherman holding the mug](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/edit-fisherman-mug-2048.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/edit-fisherman-mug-2048.jpg) |

| Model | Size | Steps | CFG | Denoising | Time | Peak |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| int8 ConvRot | 2048×2048 | 50 | 4 | 1 | 173 s | 25.2 GiB |

The fisherman of Image-1 holds the white mug of Image-2 with both hands, correct fingers, the window and the shelf of the original behind him.

<details>
<summary>Prompt</summary>

```text
Put the mug from Image-2 in the hands of the fisherman in Image-1
```

</details>

## Edit: a poster on a snowy street

| Reference | Result |
| :---: | :---: |
| [![The MIDNIGHT JAZZ poster](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/poster-int8.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/poster-int8.jpg) | [![The poster with a snowy night street behind the saxophonist](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/edit-poster-snowy-street.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/edit-poster-snowy-street.jpg) |

| Model | Size | Steps | CFG | Denoising | Time | Peak |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| int8 ConvRot | 1024×1024 | 50 | 4 | 1 | 73 s | 21.0 GiB |

The stage becomes a snowy street with lamps, and the title, the date, the saxophonist and the layout are kept - the scrambled small lines of the original too. Made at 1024×1024, so the contrast is harsher than the original's; this edit was not repeated at 2048×2048, the size where the other edits came out clean ([Editing and References](https://github.com/eduardoabreu81/sensenova-forge-neo/wiki/Editing-and-References)).

<details>
<summary>Prompt</summary>

```text
Change the background to a snowy night street, keep the poster text
```

</details>
