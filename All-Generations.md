# All generations

Every SenseNova picture generated while testing version 0.1.0 of this extension, with its prompt and settings: the good ones, the format comparisons and the ones that went wrong. Each was made **inside Forge Neo** (`neo-2.33`, commit `6d5aa3bc`) through its API, on **one NVIDIA A40 (48 GB)** with Torch 2.14 and CUDA 13.0 - except the three marked ComfyUI, which ComfyUI (commit `5f0d863`) made from the same int8 file for comparison.

The previews are reduced to 900 pixels; click one to open it. Unless a caption says otherwise: **Euler**, **SenseNova** schedule, **Shift 3**, **seed 42**, empty negative prompt, batch size 1. The captions give the checkpoint, the steps and CFG, the denoising strength and number of references (edits), the size, the time of the whole request and the peak GPU memory during it (`nvidia-smi`, in GiB). The first picture after switching checkpoints includes loading it.

The best pictures and what they show are in [Examples](https://github.com/eduardoabreu81/sensenova-forge-neo/wiki/Examples); what went wrong and how to avoid it is in [Bloopers](https://github.com/eduardoabreu81/sensenova-forge-neo/wiki/Bloopers).

## Scenes

- [Standing fox, six formats](#standing-fox-six-formats)
- [Curled-up fox, six formats](#curled-up-fox-six-formats)
- [MIDNIGHT JAZZ poster, six formats and repeats](#midnight-jazz-poster-six-formats-and-repeats)
- [MIDNIGHT JAZZ poster, turbo LoRAs and self-correction](#midnight-jazz-poster-turbo-loras-and-self-correction)
- [Woman with a diamond ring](#woman-with-a-diamond-ring)
- [Mug, fisherman and shop sign](#mug-fisherman-and-shop-sign)
- [Edit: a glossy red mug](#edit-a-glossy-red-mug)
- [Edit: the mug in the fisherman's hands](#edit-the-mug-in-the-fishermans-hands)
- [Poster edits](#poster-edits)
- [Wall clock: think mode and the trailing-number trap](#wall-clock-think-mode-and-the-trailing-number-trap)

---

### Standing fox, six formats

A40 (48 GB) · Shown on [Format Comparisons](https://github.com/eduardoabreu81/sensenova-forge-neo/wiki/Format-Comparisons), [Examples](https://github.com/eduardoabreu81/sensenova-forge-neo/wiki/Examples)

|   |   |   |
| :---: | :---: | :---: |
| [![fox-standing-bf16](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/fox-standing-bf16.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/fox-standing-bf16.jpg)<br><sub>bf16 (Comfy-Org)<br>50 steps, CFG 4<br>2048×2048, 219 s, 35.9 GiB</sub> | [![fox-standing-int8](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/fox-standing-int8.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/fox-standing-int8.jpg)<br><sub>int8 ConvRot (Comfy-Org)<br>50 steps, CFG 4<br>2048×2048, 90 s, 25.1 GiB</sub> | [![fox-standing-native-int8](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/fox-standing-native-int8.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/fox-standing-native-int8.jpg)<br><sub>Native INT8<br>50 steps, CFG 4<br>2048×2048, 152 s, 34.6 GiB</sub> |
| [![fox-standing-native-fp8](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/fox-standing-native-fp8.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/fox-standing-native-fp8.jpg)<br><sub>Native FP8<br>50 steps, CFG 4<br>2048×2048, 221 s, 20.5 GiB</sub> | [![fox-standing-gpuworks-fp8](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/fox-standing-gpuworks-fp8.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/fox-standing-gpuworks-fp8.jpg)<br><sub>gpuworks FP8<br>50 steps, CFG 4<br>2048×2048, 218 s, 20.7 GiB</sub> | [![fox-standing-gguf-q4-0](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/fox-standing-gguf-q4-0.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/fox-standing-gguf-q4-0.jpg)<br><sub>GGUF Q4_0<br>50 steps, CFG 4<br>2048×2048, 178 s, 19.2 GiB</sub> |

<details>
<summary>Prompt</summary>

```text
A red fox standing in fresh snow at dawn, looking at the camera, full body visible, soft golden backlight, shallow depth of field, wildlife photography.
```

</details>

---

### Curled-up fox, six formats

A40 (48 GB) · First round · Shown on [Bloopers](https://github.com/eduardoabreu81/sensenova-forge-neo/wiki/Bloopers), [Format Comparisons](https://github.com/eduardoabreu81/sensenova-forge-neo/wiki/Format-Comparisons)

|   |   |   |
| :---: | :---: | :---: |
| [![fox-curled-bf16](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/fox-curled-bf16.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/fox-curled-bf16.jpg)<br><sub>bf16 (Comfy-Org)<br>50 steps, CFG 4<br>2048×2048, 191 s, 35.8 GiB</sub> | [![fox-curled-int8](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/fox-curled-int8.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/fox-curled-int8.jpg)<br><sub>int8 ConvRot (Comfy-Org)<br>50 steps, CFG 4<br>2048×2048, 171 s, 18.1 GiB</sub> | [![fox-curled-native-int8](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/fox-curled-native-int8.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/fox-curled-native-int8.jpg)<br><sub>Native INT8<br>50 steps, CFG 4<br>2048×2048, 145 s, 34.6 GiB</sub> |
| [![fox-curled-native-fp8](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/fox-curled-native-fp8.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/fox-curled-native-fp8.jpg)<br><sub>Native FP8<br>50 steps, CFG 4<br>2048×2048, 239 s, 20.4 GiB</sub> | [![fox-curled-gpuworks-fp8](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/fox-curled-gpuworks-fp8.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/fox-curled-gpuworks-fp8.jpg)<br><sub>gpuworks FP8<br>50 steps, CFG 4<br>2048×2048, 243 s, 20.4 GiB</sub> | [![fox-curled-gguf-q4-0](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/fox-curled-gguf-q4-0.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/fox-curled-gguf-q4-0.jpg)<br><sub>GGUF Q4_0<br>50 steps, CFG 4<br>2048×2048, 161 s, 19.2 GiB</sub> |

<details>
<summary>Prompt</summary>

```text
A red fox curled up in fresh snow at dawn, soft golden backlight, shallow depth of field.
```

</details>

---

### MIDNIGHT JAZZ poster, six formats and repeats

A40 (48 GB) · First round · Shown on [Format Comparisons](https://github.com/eduardoabreu81/sensenova-forge-neo/wiki/Format-Comparisons), [Performance and Memory](https://github.com/eduardoabreu81/sensenova-forge-neo/wiki/Performance-and-Memory)

|   |   |   |
| :---: | :---: | :---: |
| [![poster-bf16](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/poster-bf16.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/poster-bf16.jpg)<br><sub>bf16 (Comfy-Org)<br>50 steps, CFG 4<br>2048×2048, 106 s, 36.2 GiB</sub> | [![poster-int8](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/poster-int8.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/poster-int8.jpg)<br><sub>int8 ConvRot (Comfy-Org)<br>50 steps, CFG 4<br>2048×2048, 84 s, 18.2 GiB</sub> | [![poster-native-int8](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/poster-native-int8.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/poster-native-int8.jpg)<br><sub>Native INT8<br>50 steps, CFG 4<br>2048×2048, 84 s, 20.5 GiB<br><i>18.8 dB against bf16</i></sub> |
| [![poster-native-fp8](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/poster-native-fp8.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/poster-native-fp8.jpg)<br><sub>Native FP8<br>50 steps, CFG 4<br>2048×2048, 79 s, 20.5 GiB</sub> | [![poster-gpuworks-fp8](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/poster-gpuworks-fp8.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/poster-gpuworks-fp8.jpg)<br><sub>gpuworks FP8<br>50 steps, CFG 4<br>2048×2048, 81 s, 20.8 GiB</sub> | [![poster-gguf-q4-0](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/poster-gguf-q4-0.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/poster-gguf-q4-0.jpg)<br><sub>GGUF Q4_0<br>50 steps, CFG 4<br>2048×2048, 117 s, 12.2 GiB</sub> |
| [![poster-int8-repeat-2](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/poster-int8-repeat-2.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/poster-int8-repeat-2.jpg)<br><sub>int8, run again<br>50 steps, CFG 4<br>2048×2048, 120 s, 19.2 GiB</sub> | [![poster-int8-repeat-3](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/poster-int8-repeat-3.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/poster-int8-repeat-3.jpg)<br><sub>int8, run a third time<br>50 steps, CFG 4<br>2048×2048, 79 s, 18.2 GiB<br><i>byte for byte the same as the first</i></sub> | [![poster-native-int8-repeat-2](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/poster-native-int8-repeat-2.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/poster-native-int8-repeat-2.jpg)<br><sub>Native INT8, run again<br>50 steps, CFG 4<br>2048×2048, 140 s, 20.4 GiB</sub> |

<details>
<summary>Prompt</summary>

```text
Create a concert poster with the exact title MIDNIGHT JAZZ and the date May 12.
```

</details>

---

### MIDNIGHT JAZZ poster, turbo LoRAs and self-correction

A40 (48 GB) · Shown on [Turbo LoRAs](https://github.com/eduardoabreu81/sensenova-forge-neo/wiki/Turbo-LoRAs), [Self-Correction and Think Mode](https://github.com/eduardoabreu81/sensenova-forge-neo/wiki/Self-Correction-and-Think-Mode)

|   |   |   |
| :---: | :---: | :---: |
| [![poster-turbo-8-step](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/poster-turbo-8-step.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/poster-turbo-8-step.jpg)<br><sub>int8 + 8-step LoRA<br>8 steps, CFG 1<br>2048×2048, 86 s, 19.3 GiB<br><i>the time includes applying the LoRA</i></sub> | [![poster-turbo-4-step](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/poster-turbo-4-step.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/poster-turbo-4-step.jpg)<br><sub>int8 + 4-step LoRA<br>4 steps, CFG 1<br>2048×2048, 11 s, 18.2 GiB</sub> | [![self-correction-poster](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/self-correction-poster.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/self-correction-poster.jpg)<br><sub>int8, self-correction on<br>50 steps, CFG 4<br>2048×2048, 86 s, 19.6 GiB<br><i>no revision asked: the same picture as the int8 poster</i></sub> |

<details>
<summary>Prompt</summary>

```text
Create a concert poster with the exact title MIDNIGHT JAZZ and the date May 12.

(+ <lora:sensenova_u1.6_8b_mot_8step_lora_bf16:1> for 8 steps, or <lora:SenseNova-U1.6-8B-MoT-LoRA-4step-v1.0-ComfyUI:1> for 4 steps)
```

</details>

---

### Woman with a diamond ring

A40 (48 GB) · Shown on [Turbo LoRAs](https://github.com/eduardoabreu81/sensenova-forge-neo/wiki/Turbo-LoRAs), [Examples](https://github.com/eduardoabreu81/sensenova-forge-neo/wiki/Examples)

|   |   |   |
| :---: | :---: | :---: |
| [![ring-50-steps](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/ring-50-steps.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/ring-50-steps.jpg)<br><sub>int8, 50 steps<br>50 steps, CFG 4<br>1536×2048, 100 s, 17.9 GiB</sub> | [![ring-turbo-8-step](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/ring-turbo-8-step.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/ring-turbo-8-step.jpg)<br><sub>int8 + 8-step LoRA<br>8 steps, CFG 1<br>1536×2048, 21 s, 18.0 GiB</sub> | [![ring-turbo-4-step](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/ring-turbo-4-step.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/ring-turbo-4-step.jpg)<br><sub>int8 + 4-step LoRA<br>4 steps, CFG 1<br>1536×2048, 16 s, 17.9 GiB<br><i>some fingers merge</i></sub> |

<details>
<summary>Prompt</summary>

```text
Fashion editorial photo of a young woman posing as a model, gazing at the sparkling diamond wedding ring on her left hand, raised near her face, elegant hands with natural fingers, soft studio light, 85mm lens, high detail.
```

</details>

---

### Mug, fisherman and shop sign

A40 (48 GB) · Text-to-image at 1024×1024, also the sources of the edits · Shown on [Examples](https://github.com/eduardoabreu81/sensenova-forge-neo/wiki/Examples), [Editing and References](https://github.com/eduardoabreu81/sensenova-forge-neo/wiki/Editing-and-References)

|   |   |   |
| :---: | :---: | :---: |
| [![mug](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/mug.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/mug.jpg)<br><sub>int8<br>50 steps, CFG 4<br>1024×1024, 89 s, 17.2 GiB</sub> | [![fisherman](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/fisherman.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/fisherman.jpg)<br><sub>int8<br>50 steps, CFG 4<br>1024×1024, 26 s, 17.2 GiB</sub> | [![sign-open-daily](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/sign-open-daily.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/sign-open-daily.jpg)<br><sub>int8<br>50 steps, CFG 4<br>1024×1024, 26 s, 17.2 GiB</sub> |

<details>
<summary>Prompt: mug</summary>

```text
A white ceramic coffee mug on a light oak table next to a window, soft morning light, product photography.
```

</details>

<details>
<summary>Prompt: fisherman</summary>

```text
Studio portrait of an elderly fisherman with a white beard and a yellow raincoat, soft window light, 85mm lens.
```

</details>

<details>
<summary>Prompt: shop sign</summary>

```text
A wooden shop sign that reads OPEN DAILY 9-5 in clean black letters on white paint, no other text.
```

</details>

---

### Edit: a glossy red mug

A40 (48 GB) · One reference: the mug above, as the img2img picture · Shown on [Editing and References](https://github.com/eduardoabreu81/sensenova-forge-neo/wiki/Editing-and-References), [Bloopers](https://github.com/eduardoabreu81/sensenova-forge-neo/wiki/Bloopers)

The over-contrasted ones used the seed and size that had made their picture; version 0.3.0 fixed that ([why](https://github.com/eduardoabreu81/sensenova-forge-neo/wiki/Editing-and-References#why-some-edits-came-out-burned)).

|   |   |   |
| :---: | :---: | :---: |
| [![edit-mug-1024](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/edit-mug-1024.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/edit-mug-1024.jpg)<br><sub>int8, output 1024²<br>50 steps, CFG 4, denoise 1, 1 ref.<br>1024×1024, 68 s, 21.0 GiB<br><i>over-contrasted</i></sub> | [![edit-mug-1024-ref-1mp](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/edit-mug-1024-ref-1mp.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/edit-mug-1024-ref-1mp.jpg)<br><sub>int8, output 1024², reference at 1 MP<br>50 steps, CFG 4, denoise 1, 1 ref.<br>1024×1024, 36 s, 18.2 GiB<br><i>over-contrasted</i></sub> | [![edit-mug-1024-cfg-norm-global](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/edit-mug-1024-cfg-norm-global.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/edit-mug-1024-cfg-norm-global.jpg)<br><sub>int8, output 1024², cfg_norm global<br>50 steps, CFG 4, denoise 1, 1 ref.<br>1024×1024, 67 s, 21.0 GiB<br><i>over-contrasted</i></sub> |
| [![edit-mug-1024-comfyui](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/edit-mug-1024-comfyui.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/edit-mug-1024-comfyui.jpg)<br><sub>ComfyUI, int8<br>50 steps, CFG 4, euler / simple<br>1024×1024<br><i>over-contrasted too</i></sub> | [![edit-mug-2048](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/edit-mug-2048.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/edit-mug-2048.jpg)<br><sub>int8, output 2048²<br>50 steps, CFG 4, denoise 1, 1 ref.<br>2048×2048, 197 s, 25.1 GiB<br><i>clean</i></sub> | [![edit-mug-2048-comfyui](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/edit-mug-2048-comfyui.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/edit-mug-2048-comfyui.jpg)<br><sub>ComfyUI, int8<br>50 steps, CFG 4, euler / simple<br>2048×2048<br><i>clean</i></sub> |

<details>
<summary>Prompt</summary>

```text
Make the mug glossy red and add a thin wisp of steam rising from it, keep everything else
```

</details>

---

### Edit: the mug in the fisherman's hands

A40 (48 GB) · Two references: the fisherman (img2img picture, Image-1) and the mug (ImageStitch, Image-2) · Shown on [Editing and References](https://github.com/eduardoabreu81/sensenova-forge-neo/wiki/Editing-and-References), [Bloopers](https://github.com/eduardoabreu81/sensenova-forge-neo/wiki/Bloopers)

The over-contrasted ones used the seed and size that had made their picture; version 0.3.0 fixed that ([why](https://github.com/eduardoabreu81/sensenova-forge-neo/wiki/Editing-and-References#why-some-edits-came-out-burned)).

|   |   |   |
| :---: | :---: | :---: |
| [![edit-fisherman-mug-1024](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/edit-fisherman-mug-1024.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/edit-fisherman-mug-1024.jpg)<br><sub>int8, output 1024²<br>50 steps, CFG 4, denoise 1, 2 ref.<br>1024×1024, 116 s, 25.1 GiB<br><i>over-contrasted</i></sub> | [![edit-fisherman-mug-1024-ref-1mp](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/edit-fisherman-mug-1024-ref-1mp.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/edit-fisherman-mug-1024-ref-1mp.jpg)<br><sub>int8, 1024², references at 1 MP<br>50 steps, CFG 4, denoise 1, 2 ref.<br>1024×1024, 44 s, 19.3 GiB<br><i>over-contrasted</i></sub> | [![edit-fisherman-mug-1024-cfg-2-5](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/edit-fisherman-mug-1024-cfg-2-5.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/edit-fisherman-mug-1024-cfg-2-5.jpg)<br><sub>int8, 1024², CFG 2.5<br>50 steps, CFG 2.5, denoise 1, 1 ref.<br>1024×1024, 83 s, 19.2 GiB<br><i>the mug turns blue; the image info records 1 reference, not 2</i></sub> |
| [![edit-fisherman-mug-1024-cfg-1](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/edit-fisherman-mug-1024-cfg-1.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/edit-fisherman-mug-1024-cfg-1.jpg)<br><sub>int8, 1024², CFG 1<br>50 steps, CFG 1, denoise 1, 2 ref.<br>1024×1024, 72 s, 20.0 GiB<br><i>ignores the edit</i></sub> | [![edit-fisherman-mug-1024-cfg-norm-global](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/edit-fisherman-mug-1024-cfg-norm-global.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/edit-fisherman-mug-1024-cfg-norm-global.jpg)<br><sub>int8, 1024², cfg_norm global<br>50 steps, CFG 4, denoise 1, 2 ref.<br>1024×1024, 135 s, 21.4 GiB<br><i>over-contrasted</i></sub> | [![edit-fisherman-mug-1024-cfg-norm-channel](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/edit-fisherman-mug-1024-cfg-norm-channel.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/edit-fisherman-mug-1024-cfg-norm-channel.jpg)<br><sub>int8, 1024², cfg_norm channel<br>50 steps, CFG 4, denoise 1, 2 ref.<br>1024×1024, 112 s, 25.0 GiB<br><i>over-contrasted</i></sub> |
| [![edit-fisherman-mug-img2img-refine](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/edit-fisherman-mug-img2img-refine.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/edit-fisherman-mug-img2img-refine.jpg)<br><sub>int8, plain img2img of the 1024² edit<br>50 steps, CFG 1, denoise 0.35<br>1024×1024, 6 s, 17.3 GiB<br><i>harsher still</i></sub> | [![edit-fisherman-mug-2048](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/edit-fisherman-mug-2048.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/edit-fisherman-mug-2048.jpg)<br><sub>int8, output 2048²<br>50 steps, CFG 4, denoise 1, 2 ref.<br>2048×2048, 172 s, 25.2 GiB<br><i>clean</i></sub> |    |

<details>
<summary>Prompt (edits)</summary>

```text
Put the mug from Image-2 in the hands of the fisherman in Image-1
```

</details>

<details>
<summary>Prompt (plain img2img refine, reference setting off)</summary>

```text
Portrait of an elderly fisherman with a white beard in a yellow raincoat holding a white mug, soft window light, natural photo
```

</details>

---

### Poster edits

A40 (48 GB) · Shown on [Editing and References](https://github.com/eduardoabreu81/sensenova-forge-neo/wiki/Editing-and-References), [Examples](https://github.com/eduardoabreu81/sensenova-forge-neo/wiki/Examples)

|   |   |
| :---: | :---: |
| [![edit-poster-snowy-street](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/edit-poster-snowy-street.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/edit-poster-snowy-street.jpg)<br><sub>int8, the int8 poster as the reference<br>50 steps, CFG 4, denoise 1, 1 ref.<br>1024×1024, 73 s, 21.0 GiB</sub> | [![edit-poster-fox](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/edit-poster-fox.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/edit-poster-fox.jpg)<br><sub>int8, the poster (Image-1) + the curled fox (Image-2)<br>50 steps, CFG 4, denoise 1, 2 ref.<br>1024×1024, 112 s, 25.1 GiB</sub> |

<details>
<summary>Prompt: snowy street</summary>

```text
Change the background to a snowy night street, keep the poster text
```

</details>

<details>
<summary>Prompt: fox on the poster</summary>

```text
Put the fox from Image-2 on the poster of Image-1, keep the poster text
```

</details>

---

### Wall clock: think mode and the trailing-number trap

A40 (48 GB) · Shown on [Self-Correction and Think Mode](https://github.com/eduardoabreu81/sensenova-forge-neo/wiki/Self-Correction-and-Think-Mode), [Troubleshooting](https://github.com/eduardoabreu81/sensenova-forge-neo/wiki/Troubleshooting), [Bloopers](https://github.com/eduardoabreu81/sensenova-forge-neo/wiki/Bloopers)

|   |   |   |
| :---: | :---: | :---: |
| [![clock-trailing-number-forge](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/clock-trailing-number-forge.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/clock-trailing-number-forge.jpg)<br><sub>int8, 50 steps, CFG 4, think off<br>prompt ends in <code>9:15</code><br>1024×1024, 27 s, 17.2 GiB<br><i>burned: read as weight 15</i></sub> | [![clock-think-trailing-number](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/clock-think-trailing-number.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/clock-think-trailing-number.jpg)<br><sub>int8, 50 steps, CFG 4, think on (1024 tokens)<br>prompt ends in <code>9:15</code><br>1024×1024, 135 s, 19.5 GiB<br><i>burned; the reasoning got 12:40 from 9 o'clock</i></sub> | [![clock-trailing-number-comfyui](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/clock-trailing-number-comfyui.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/clock-trailing-number-comfyui.jpg)<br><sub>ComfyUI, int8<br>50 steps, CFG 4, euler / simple<br>1024×1024<br><i>prompt ends in 9:15: clean (no weight syntax)</i></sub> |
| [![clock-plain](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/clock-plain.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/clock-plain.jpg)<br><sub>int8, 50 steps, CFG 4, think off<br>prompt ends in <code>9:15 in the morning</code><br>1024×1024, 29 s, 17.2 GiB<br><i>clean</i></sub> | [![clock-think](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/clock-think.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/clock-think.jpg)<br><sub>int8, 50 steps, CFG 4, think on (1024 tokens)<br>prompt ends in <code>9:15 in the morning</code><br>1024×1024, 136 s, 19.4 GiB<br><i>clean; the reasoning got 12:55</i></sub> |    |

<details>
<summary>Prompt (burned in Forge Neo)</summary>

```text
A wall clock showing the time three hours and forty minutes after 9:15
```

</details>

<details>
<summary>Prompt (clean)</summary>

```text
A wall clock showing the time three hours and forty minutes after 9:15 in the morning
```

</details>
