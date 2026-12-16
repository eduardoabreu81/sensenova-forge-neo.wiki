# Overview

Every option tested so far, rated from 1 to 5 for **quality** and for **speed**, as a quick map. The ratings come from looking at the pictures, from the PSNR against the bf16 picture where we measured it, and from the measured times on one NVIDIA A40 (48 GB); the linked pages have the numbers, the pictures and the settings.

| Rating | |
| --- | --- |
| 🟦🟦🟦🟦🟦 | 5 - the best tested |
| 🟩🟩🟩🟩 | 4 - good |
| 🟨🟨🟨 | 3 - acceptable |
| 🟧🟧 | 2 - weak |
| 🟥 | 1 - do not use |

Speed is relative within each table. Ratings are from individual tests, not benchmarks.

## Checkpoints

| Option | Quality | Speed | Notes |
| --- | --- | --- | --- |
| **int8 ConvRot** (Comfy-Org) - recommended | 🟦🟦🟦🟦🟦 | 🟦🟦🟦🟦🟦 | 32.2 dB against bf16; the fastest (90 s for the standing fox, loading included); 17.6 GB |
| bf16 (Comfy-Org) | 🟦🟦🟦🟦🟦 | 🟨🟨🟨 | The reference; 35.1 GB, about 36 GiB of GPU memory |
| Native FP8 (SenseNova) | 🟦🟦🟦🟦🟦 | 🟩🟩🟩🟩 | The closest to bf16 (34.4 dB); converted to INT8 ConvRot at load, so loading is slow and sampling is as fast as int8 |
| gpuworks FP8 | 🟩🟩🟩🟩 | 🟩🟩🟩🟩 | 30.6 dB; same conversion as Native FP8; its 5 shards must be merged into one file first |
| Native INT8 (SenseNova) | 🟩🟩🟩🟩 | 🟩🟩🟩🟩 | 29.9 dB on the fox, 18.8 dB on the poster; same speed as int8 once loaded; 34.6 GiB peak with its first picture |
| GGUF Q4_0 (SenseNova) | 🟩🟩🟩🟩 | 🟧🟧 | The lowest PSNR (23.4 dB) yet the same pose, composition and anatomy; about 40% slower than int8 once loaded; the smallest file (12.3 GB) and the lowest peak (12.2 GiB) |

Details: [Models](https://github.com/eduardoabreu81/sensenova-forge-neo/wiki/Models), [Format Comparisons](https://github.com/eduardoabreu81/sensenova-forge-neo/wiki/Format-Comparisons)

## Sampling

| Option | Quality | Speed | Notes |
| --- | --- | --- | --- |
| SenseNova-U1.6 preset: Euler, SenseNova, 50 steps, CFG 4, Shift 3 | 🟦🟦🟦🟦🟦 | 🟧🟧 | Upstream's settings; small secondary text on a busy poster can come out scrambled |
| 8-step LoRA (Comfy-Org), CFG 1 | 🟩🟩🟩🟩 | 🟩🟩🟩🟩 | Clean poster and correct hands; follows the prompt a little less; 21 s for 1536×2048 |
| 4-step LoRA (SenseNova), CFG 1 | 🟨🟨🟨 | 🟦🟦🟦🟦🟦 | Clean poster in 11 s at 2048×2048; some fingers merge |

Details: [Turbo LoRAs](https://github.com/eduardoabreu81/sensenova-forge-neo/wiki/Turbo-LoRAs), [Settings and Controls](https://github.com/eduardoabreu81/sensenova-forge-neo/wiki/Settings-and-Controls)

## Sizes (text to image)

| Option | Quality | Speed | Notes |
| --- | --- | --- | --- |
| 2048×2048 (about 4 MP, upstream's size) | 🟦🟦🟦🟦🟦 | 🟨🟨🟨 | 80-90 s with int8 once loaded |
| 1536×2048 | 🟦🟦🟦🟦🟦 | 🟨🟨🟨 | 100 s with int8 |
| 1024×1024 | 🟩🟩🟩🟩 | 🟦🟦🟦🟦🟦 | 26 s; a product photo, a portrait and exact text all came out clean |

Details: [Performance and Memory](https://github.com/eduardoabreu81/sensenova-forge-neo/wiki/Performance-and-Memory)

## Editing

| Option | Quality | Speed | Notes |
| --- | --- | --- | --- |
| One reference, any seed (version 0.3.0) | 🟦🟦🟦🟦🟦 | 🟩🟩🟩🟩 | Clean at 1024×1024 and at 2048×2048, also with the seed that made the picture |
| One reference, output 2048×2048 | 🟦🟦🟦🟦🟦 | 🟧🟧 | Clean, matches ComfyUI; 197 s |
| Two references, output 2048×2048 | 🟦🟦🟦🟦🟦 | 🟧🟧 | Clean, correct hands holding the referenced mug; 173 s |
| One reference, output 1024×1024, the seed that made the picture, before 0.3.0 | 🟧🟧 | 🟩🟩🟩🟩 | The edit is made, but over-contrasted - ComfyUI too |
| Two references, output 1024×1024, the same seed, before 0.3.0 | 🟧🟧 | 🟨🟨🟨 | Right composition, over-contrasted |
| Poster edits at 1024×1024 (new background, a fox added) | 🟨🟨🟨 | 🟩🟩🟩🟩 | Both changes made; the poster's text is kept as it was |
| References at 1 MP, the same seed, before 0.3.0 | 🟧🟧 | 🟦🟦🟦🟦🟦 | Faster (36 s), still over-contrasted |
| CFG 2.5 or CFG 1, output 1024×1024 | 🟥 | not rated | CFG 1 ignores the edit; at CFG 2.5 the mug came out blue |
| CFG normalization global / channel, the same seed, before 0.3.0 | 🟧🟧 | not rated | Did not take the over-contrast away; without it the edits are clean since 0.3.0 |
| Plain img2img (denoise 0.35) over an over-contrasted edit | 🟥 | 🟦🟦🟦🟦🟦 | Made it harsher |

Details: [Editing and References](https://github.com/eduardoabreu81/sensenova-forge-neo/wiki/Editing-and-References)

## Think mode and self-correction

| Option | Quality | Speed | Notes |
| --- | --- | --- | --- |
| Self-correction | not rated | not rated | In its one test the model ended without asking for a revision, so the first picture was the result |
| Think mode | 🟩🟩🟩🟩 | 🟧🟧 | Right reasoning on the clock prompt (12:55, as ComfyUI) and a clean picture; the hands still miss the exact time; 136 s instead of 29 s |

Details: [Self-Correction and Think Mode](https://github.com/eduardoabreu81/sensenova-forge-neo/wiki/Self-Correction-and-Think-Mode)

## The short version

- **A 48 GB card:** the int8 ConvRot checkpoint, the SenseNova-U1.6 preset (sensenova on an older Forge Neo), 2048×2048 for finals and edits, 1024×1024 for quick text-to-image.
- **Least disk and GPU memory:** GGUF Q4_0 - 12.3 GB on disk, 12-19 GiB peak, about 40% slower than int8. Smaller cards have not been tested.
- **Drafts:** the 8-step LoRA at CFG 1; the 4-step one when speed matters more than hands.
- **Edits:** any size from 1024×1024 to 2048×2048, any seed. Leave CFG at 4.
- **Closest to bf16 at half the size:** Native FP8 (converted to INT8 ConvRot at load).
