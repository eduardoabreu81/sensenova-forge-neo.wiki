# Format comparisons

The same prompt and seed generated with each checkpoint format, to see what each format changes. For a quick summary see the [Overview](https://github.com/eduardoabreu81/sensenova-forge-neo/wiki/Overview); where to get each file is in [Models](https://github.com/eduardoabreu81/sensenova-forge-neo/wiki/Models); times and memory are also in [Performance and Memory](https://github.com/eduardoabreu81/sensenova-forge-neo/wiki/Performance-and-Memory).

In short: **every format draws the same picture** - same pose, same composition, correct anatomy - and differs only in fine detail. **Native FP8** is the closest to bf16, **int8 ConvRot** is close and the fastest, **GGUF Q4_0** differs the most in detail but is the smallest. A prompt that goes wrong goes wrong in every format.

All pictures: one NVIDIA A40 (48 GB), Forge Neo `neo-2.33`, 2048×2048, Euler, SenseNova schedule, 50 steps, CFG 4, Shift 3, seed 42. PSNR is measured against the bf16 picture of the same prompt: the higher, the closer.

- [Standing fox](#standing-fox)
- [Concert poster](#concert-poster)
- [Curled-up fox](#curled-up-fox)

## Standing fox

| | | |
| :---: | :---: | :---: |
| [![bf16](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/fox-standing-bf16.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/fox-standing-bf16.jpg)<br><sub>**bf16** (Comfy-Org) - reference</sub> | [![Native FP8](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/fox-standing-native-fp8.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/fox-standing-native-fp8.jpg)<br><sub>**Native FP8** - 34.4 dB</sub> | [![int8](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/fox-standing-int8.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/fox-standing-int8.jpg)<br><sub>**int8 ConvRot** (Comfy-Org) - 32.2 dB</sub> |
| [![gpuworks FP8](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/fox-standing-gpuworks-fp8.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/fox-standing-gpuworks-fp8.jpg)<br><sub>**gpuworks FP8** - 30.6 dB</sub> | [![Native INT8](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/fox-standing-native-int8.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/fox-standing-native-int8.jpg)<br><sub>**Native INT8** - 29.9 dB</sub> | [![GGUF Q4_0](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/fox-standing-gguf-q4-0.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/fox-standing-gguf-q4-0.jpg)<br><sub>**GGUF Q4_0** - 23.4 dB</sub> |

| Format | PSNR vs bf16 | Time | Peak GPU memory |
| --- | ---: | ---: | ---: |
| bf16 (Comfy-Org) | - | 219 s | 35.9 GiB |
| Native FP8 | 34.4 dB | 221 s | 20.5 GiB |
| int8 ConvRot (Comfy-Org) | 32.2 dB | **90 s** | 25.1 GiB |
| gpuworks FP8 | 30.6 dB | 219 s | 20.7 GiB |
| Native INT8 | 29.9 dB | 152 s | 34.6 GiB |
| GGUF Q4_0 | 23.4 dB | 179 s | **19.2 GiB** |

Each time is the whole request and includes loading that checkpoint; the two FP8 files are converted to INT8 ConvRot during that load, which is why they take as long as bf16 here although they sample as fast as int8 ([Performance and Memory](https://github.com/eduardoabreu81/sensenova-forge-neo/wiki/Performance-and-Memory#once-the-model-is-loaded)).

Native INT8 and Comfy-Org's int8 both store INT8 ConvRot weights, yet they are not identical: Comfy-Org's file also quantizes the token embeddings, and the two were converted separately.

<details>
<summary>Prompt</summary>

```text
A red fox standing in fresh snow at dawn, looking at the camera, full body visible, soft golden backlight, shallow depth of field, wildlife photography.
```

</details>

## Concert poster

The upstream self-correction example prompt. Text prompts are chaotic: a small difference early in sampling changes the whole layout, so the PSNR here says little about quality. Native INT8 drifted the most (18.8 dB) even though its weights are almost the same as Comfy-Org's int8. The title and date come out right in every format. Five formats put one saxophonist under the title; Native FP8 drew a whole band instead. Every format but GGUF added small lines of text under the date, and they came out scrambled; the GGUF poster has none.

| | | |
| :---: | :---: | :---: |
| [![bf16](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/poster-bf16.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/poster-bf16.jpg)<br><sub>**bf16** - 105 s, 36.2 GiB</sub> | [![int8](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/poster-int8.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/poster-int8.jpg)<br><sub>**int8 ConvRot** - 84 s, 18.2 GiB</sub> | [![Native INT8](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/poster-native-int8.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/poster-native-int8.jpg)<br><sub>**Native INT8** - 84 s, 20.5 GiB, 18.8 dB</sub> |
| [![Native FP8](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/poster-native-fp8.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/poster-native-fp8.jpg)<br><sub>**Native FP8** - 79 s, 20.5 GiB</sub> | [![gpuworks FP8](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/poster-gpuworks-fp8.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/poster-gpuworks-fp8.jpg)<br><sub>**gpuworks FP8** - 81 s, 20.8 GiB</sub> | [![GGUF Q4_0](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/poster-gguf-q4-0.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/poster-gguf-q4-0.jpg)<br><sub>**GGUF Q4_0** - 117 s, 12.2 GiB</sub> |

Each poster was the second picture after loading its checkpoint (the curled-up fox came first), so these times are sampling without loading: GGUF Q4_0 is about 40% slower than int8 and uses the least memory.

<details>
<summary>Prompt</summary>

```text
Create a concert poster with the exact title MIDNIGHT JAZZ and the date May 12.
```

</details>

## Curled-up fox

The first round of the comparison. The fox comes out as a ball of fur, without a believable body, in **every** format - and in ComfyUI too. It is the prompt and the model, not the format or the extension, which is why the comparison was redone with the standing fox above. Kept as a record; see [Bloopers](https://github.com/eduardoabreu81/sensenova-forge-neo/wiki/Bloopers#the-fox-that-curled-into-a-ball).

| | | |
| :---: | :---: | :---: |
| [![bf16](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/fox-curled-bf16.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/fox-curled-bf16.jpg)<br><sub>**bf16** - 191 s</sub> | [![int8](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/fox-curled-int8.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/fox-curled-int8.jpg)<br><sub>**int8 ConvRot** - 171 s</sub> | [![Native INT8](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/fox-curled-native-int8.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/fox-curled-native-int8.jpg)<br><sub>**Native INT8** - 145 s</sub> |
| [![Native FP8](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/fox-curled-native-fp8.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/fox-curled-native-fp8.jpg)<br><sub>**Native FP8** - 239 s</sub> | [![gpuworks FP8](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/fox-curled-gpuworks-fp8.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/fox-curled-gpuworks-fp8.jpg)<br><sub>**gpuworks FP8** - 243 s</sub> | [![GGUF Q4_0](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/fox-curled-gguf-q4-0.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/fox-curled-gguf-q4-0.jpg)<br><sub>**GGUF Q4_0** - 161 s</sub> |

Times include loading each checkpoint.

<details>
<summary>Prompt</summary>

```text
A red fox curled up in fresh snow at dawn, soft golden backlight, shallow depth of field.
```

</details>
