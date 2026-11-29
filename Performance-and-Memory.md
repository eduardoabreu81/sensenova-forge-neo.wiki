# Performance and memory

Everything here was measured on **one NVIDIA A40 (48 GB)** on 28-29 November 2026, with Forge Neo `neo-2.33` (commit `6d5aa3bc`), Torch 2.14 with CUDA 13.0, and version 0.1.0 of the extension. These are individual measurements, not guarantees: other GPUs, drives and settings will differ.

- **Time** is the whole request through Forge's API, which runs the same processing as the Generate button. The first picture after switching checkpoints includes loading it.
- **Peak** is the most GPU memory in use during the request, read from `nvidia-smi` every 0.2 s, in GiB. It counts everything on the card, so it depends on what was loaded before; it is not the least memory the model needs.
- Unless noted: Euler, SenseNova schedule, 50 steps, CFG 4, Shift 3, seed 42, batch size 1.

> [!NOTE]
> Only the A40 was tested. We do not know yet how the model behaves on 24, 16 or 12 GB cards, where Forge Neo would have to keep part of it off the GPU.

## Checkpoint formats

### First picture, loading included

The [standing fox](https://github.com/eduardoabreu81/sensenova-forge-neo/wiki/Format-Comparisons#standing-fox), 2048×2048, each format loaded for this picture:

| Format | File size | Time | Peak |
| --- | ---: | ---: | ---: |
| int8 ConvRot (Comfy-Org) | 17.6 GB | **90 s** | 25.1 GiB |
| Native INT8 | 18.9 GB | 152 s | 34.6 GiB |
| GGUF Q4_0 | 12.3 GB | 179 s | **19.2 GiB** |
| gpuworks FP8 | 18.9 GB | 219 s | 20.7 GiB |
| bf16 (Comfy-Org) | 35.1 GB | 219 s | 35.9 GiB |
| Native FP8 | 18.9 GB | 221 s | 20.5 GiB |

The two FP8 files are converted to INT8 ConvRot layer by layer while they load, which is most of their extra time here. Native INT8 reached 34.6 GiB with its first picture in both rounds (the curled-up fox too) and 20.5 GiB with the next one.

### Once the model is loaded

The [concert poster](https://github.com/eduardoabreu81/sensenova-forge-neo/wiki/Format-Comparisons#concert-poster), 2048×2048, the second picture after loading each checkpoint:

| Format | Time | Peak |
| --- | ---: | ---: |
| Native FP8 | **79 s** | 20.5 GiB |
| gpuworks FP8 | 81 s | 20.8 GiB |
| Native INT8 | 84 s | 20.5 GiB |
| int8 ConvRot (Comfy-Org) | 84 s | 18.2 GiB |
| bf16 (Comfy-Org) | 105 s | 36.2 GiB |
| GGUF Q4_0 | 117 s | **12.2 GiB** |

Once loaded, the four INT8 runs (int8, Native INT8 and both FP8 files after conversion) sample at the same speed; bf16 is about 25% slower and GGUF Q4_0 about 40% slower, with the least memory. The same int8 poster took 84 s, 120 s and 79 s in three runs; the third picture was byte for byte the first.

## Sizes (int8, 50 steps)

| Picture | Size | Time | Peak |
| --- | --- | ---: | ---: |
| Fisherman portrait | 1024×1024 | 26 s | 17.2 GiB |
| Shop sign | 1024×1024 | 26 s | 17.2 GiB |
| Mug | 1024×1024 | 89 s | 17.2 GiB |
| Woman with a ring | 1536×2048 | 100 s | 17.9 GiB |
| Concert poster | 2048×2048 | 79-84 s | 18.2 GiB |

The mug was the first of these three prompts and took 89 s; the next two, with the same settings, took 26 s each, so 26 s is the time to expect.

## Turbo LoRAs (int8, CFG 1)

| Picture | Size | 50 steps, CFG 4 | 8-step LoRA | 4-step LoRA |
| --- | --- | ---: | ---: | ---: |
| Woman with a ring | 1536×2048 | 100 s | **21 s** | **16 s** |
| Concert poster | 2048×2048 | 84 s | 86 s* | **11 s** |

\* The first picture with the 8-step LoRA includes applying it to the model. Peaks stayed at 18-19 GiB. More in [Turbo LoRAs](https://github.com/eduardoabreu81/sensenova-forge-neo/wiki/Turbo-LoRAs).

## Editing (int8, denoising strength 1)

| Edit | Output | References | Time | Peak |
| --- | --- | --- | ---: | ---: |
| Glossy red mug | 1024×1024 | 1, automatic size | 68 s | 21.0 GiB |
| Glossy red mug | 1024×1024 | 1, at 1 MP | **36 s** | 18.2 GiB |
| Glossy red mug | 2048×2048 | 1, automatic size | 197 s | 25.1 GiB |
| Mug in the fisherman's hands | 1024×1024 | 2, automatic size | 116 s | 25.1 GiB |
| Mug in the fisherman's hands | 1024×1024 | 2, at 1 MP | 44 s | 19.3 GiB |
| Mug in the fisherman's hands | 2048×2048 | 2, automatic size | 173 s | 25.2 GiB |
| New background for the poster | 1024×1024 | 1, automatic size | 73 s | 21.0 GiB |
| Fox added to the poster | 1024×1024 | 2, automatic size | 112 s | 25.1 GiB |

References go into the prompt: by default each is resized to about 4 MP (4096 image tokens of 32×32 pixels) when there are one or two, whatever the output size. Smaller references (**[SenseNova] Size of each reference image**) are faster and lighter, but at 1024×1024 output they did not make the edit any cleaner ([Editing and References](https://github.com/eduardoabreu81/sensenova-forge-neo/wiki/Editing-and-References)).

## Self-correction and think mode

| Option | Picture | Time | Peak |
| --- | --- | ---: | ---: |
| Self-correction, int8 | Concert poster, 2048×2048 | 86 s | 19.6 GiB |
| Think mode off, int8 | Wall clock, 1024×1024 | 29 s | 17.2 GiB |
| Think mode on (1024 tokens), int8 | Wall clock, 1024×1024 | 136 s | 19.4 GiB |

The model wrote one token and ended its turn after the first picture, so this is one picture plus reading it back ([Self-Correction and Think Mode](https://github.com/eduardoabreu81/sensenova-forge-neo/wiki/Self-Correction-and-Think-Mode)).

Think mode used its whole 1024-token budget: with this prompt the model does not close its reasoning early.

## In short

- **Fastest:** int8 ConvRot - 26 s at 1024×1024, about 80-90 s at 2048×2048 - and the turbo LoRAs on top of it.
- **Least GPU memory:** GGUF Q4_0, 12.2 GiB once loaded at 2048×2048, about 40% slower.
- **bf16** needs about 36 GiB on the card.
- **Edits** cost more than text-to-image at the same size, because the references are read too; two references at 2048×2048 took about 3 minutes.
