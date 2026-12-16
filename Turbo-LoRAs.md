# Turbo LoRAs

Two distilled LoRAs make SenseNova-U1.6 draw in 8 or 4 steps instead of 50, without the negative pass (CFG 1). They load as ordinary Forge LoRAs - no extra code or setting.

## Files

| LoRA | File | Steps |
| --- | --- | ---: |
| 8-step (Comfy-Org) | [`sensenova_u1.6_8b_mot_8step_lora_bf16.safetensors`](https://huggingface.co/Comfy-Org/SenseNova-U1/blob/main/loras/sensenova_u1.6_8b_mot_8step_lora_bf16.safetensors) | 8 |
| 4-step (SenseNova) | [`SenseNova-U1.6-8B-MoT-LoRA-4step-v1.0-ComfyUI.safetensors`](https://huggingface.co/sensenova/SenseNova-U1.6-8B-MoT-LoRAs/blob/main/SenseNova-U1.6-8B-MoT-LoRA-4step-v1.0-ComfyUI.safetensors) | 4 |

Put them in `models/Lora`. Use one at a time.

## Settings

| | 8-step LoRA | 4-step LoRA |
| --- | --- | --- |
| Prompt tag | `<lora:sensenova_u1.6_8b_mot_8step_lora_bf16:1>` | `<lora:SenseNova-U1.6-8B-MoT-LoRA-4step-v1.0-ComfyUI:1>` |
| Sampler / Schedule | Euler / SenseNova | Euler / SenseNova |
| Steps | 8 | 4 |
| CFG | 1 | 1 |
| Shift | 3 | 3 |

Both were tested with the **int8 ConvRot** checkpoint at weight 1; with other checkpoint formats they have not been tried.

## The poster

| | | |
| :---: | :---: | :---: |
| ![50 steps](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/poster-int8.jpg)<br><sub>**50 steps, CFG 4** - 84 s</sub> | ![8-step LoRA](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/poster-turbo-8-step.jpg)<br><sub>**8-step LoRA, CFG 1** - 86 s*</sub> | ![4-step LoRA](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/poster-turbo-4-step.jpg)<br><sub>**4-step LoRA, CFG 1** - 11 s</sub> |

2048×2048, seed 42. \* The first picture with the 8-step LoRA includes applying it to the model.

Both LoRAs made a clean poster: the title and date right, and none of the scrambled small lines the 50-step picture added under the date.

## Hands and the ring

| | | |
| :---: | :---: | :---: |
| ![50 steps](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/ring-50-steps.jpg)<br><sub>**50 steps, CFG 4** - 100 s</sub> | ![8-step LoRA](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/ring-turbo-8-step.jpg)<br><sub>**8-step LoRA** - 21 s</sub> | ![4-step LoRA](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/ring-turbo-4-step.jpg)<br><sub>**4-step LoRA** - 16 s</sub> |

1536×2048, seed 42.

- **Hands:** correct at 50 and 8 steps; at 4 steps some fingers merge.
- **Following the prompt:** at 50 steps the woman looks at the ring on her raised hand; with both LoRAs she looks away from it, and the scene becomes a softer, closer portrait.
- **Speed:** 21 s and 16 s against 100 s - about 5 and 6 times faster.

<details>
<summary>Prompt</summary>

```text
Fashion editorial photo of a young woman posing as a model, gazing at the sparkling diamond wedding ring on her left hand, raised near her face, elegant hands with natural fingers, soft studio light, 85mm lens, high detail.
```

</details>

## Which one

**The 8-step LoRA is the best trade-off:** clean pictures and correct hands at about a fifth of the time. The 4-step LoRA is faster still and fine for posters and drafts, but check the hands. For the closest adherence to a detailed prompt, use 50 steps.

For editing, the 8-step LoRA at CFG 1 changed the title and one object of a 2048×2048 poster cleanly. Not tested: the 4-step LoRA for editing, and the LoRAs with other checkpoint formats, at other weights, or together with other LoRAs.
