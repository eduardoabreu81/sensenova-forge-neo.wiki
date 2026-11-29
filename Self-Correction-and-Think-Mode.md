# Self-correction and think mode

SenseNova-U1.6 is a language model as well as an image model, and upstream uses that in two ways: it can **reason in text before drawing** (think mode) and it can **look at its own picture, critique it and draw a revision** (self-correction). Both are in this extension as settings under **Settings → Stable Diffusion → SenseNova**. Think mode works and matches ComfyUI; self-correction is still **experimental**. This page says what each does and what has been tested so far.

## Self-correction

**[SenseNova] Self-correction (txt2img)**, off by default.

### What it does

It follows upstream's `interleave_gen` and ComfyUI's self-correction loop, inside one txt2img generation:

1. Forge draws the first picture as usual.
2. The understanding tower reads that picture back, and the model writes text after it - a critique.
3. If the model asks for another image, the generation tower draws a revision from the whole history: the prompt, every picture so far and every critique. Each revision uses the seed plus its round number, with the same size, sampler, steps and CFG.
4. This repeats until the model ends its turn, or until **[SenseNova] Self-correction: most images per generation** is reached (5 by default, 2 to 10). Each critique may be up to 1024 tokens.

The last picture is the generation's result. With **[SenseNova] Self-correction: also save the images it revised** (on by default) the earlier pictures are saved beside it with `-sc1`, `-sc2`, ... in the file name. The critiques go into the image info as `SenseNova self-correction`, on one line, and the number of pictures as `SenseNova self-correction images`; the console prints each critique too.

### Limits

- txt2img only, **batch size 1** - with a larger batch the pictures are drawn without it, and the console says so.
- **Hires fix is skipped** while it runs (it would only redo the last picture), with a message.
- Prompt editing (`[from:to:when]`) and `AND` are not supported; the first picture is then the result, with a message.
- After the first round the negative prompt's text is no longer used, as upstream does.
- Upstream made it for text-heavy pictures such as posters and infographics.

### Tested so far

| | |
| --- | --- |
| [![The MIDNIGHT JAZZ poster with self-correction on](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/self-correction-poster.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/self-correction-poster.jpg) | One run, int8 checkpoint, the *MIDNIGHT JAZZ* poster at 2048×2048, 50 steps, CFG 4, seed 42, up to 5 pictures. The model wrote one token and **ended its turn without asking for a revision**, so the result is the first picture - the same as the [int8 poster without self-correction](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/poster-int8.jpg) (`SenseNova self-correction images: 1`, 86 s, 19.6 GiB). |

So the loop ran end to end on the GPU, but **no revision has been seen yet**: we cannot say yet how much it improves a picture. Results with more prompts will be added here.

## Think mode

**[SenseNova] Think mode**, off by default, with **[SenseNova] Think mode: most tokens of reasoning** (1024, upstream's default; 64 to 4096).

### What it does

As upstream's think mode does, the assistant turn opens with `<think>` and the model writes its reasoning about the prompt greedily, up to `</think>` or the token budget. The reasoning then becomes part of the prompt, which is read again, and the picture is drawn from it. The reasoning is printed in the console and saved in the image info as `SenseNova thinking`. Upstream offers it for prompts that need reasoning - a calculation, a time, a count. The negative prompt never thinks.

### Tested

| Think mode off | Think mode on |
| :---: | :---: |
| [![A wall clock, think mode off](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/clock-plain.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/clock-plain.jpg)<br><sub>29 s, 17.2 GiB</sub> | [![A wall clock, think mode on](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/clock-think.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/clock-think.jpg)<br><sub>136 s, 19.4 GiB</sub> |

int8 ConvRot, 1024×1024, Euler, SenseNova, 50 steps, CFG 4, Shift 3, seed 42, 1024 tokens of reasoning, on an NVIDIA A40.

<details>
<summary>Prompt</summary>

```text
A wall clock showing the time three hours and forty minutes after 9:15 in the morning
```

</details>

- **The reasoning is right.** It works out 9:15 + 3 hours 40 minutes = **12:55**, the same answer ComfyUI's think mode gives for this prompt. The model's reasoning follows numbered steps - understanding the instruction, the calculation, the framing, the light and color, the style - and ends with an "Explicit Prompt" such as *"A realistic photo of a wall clock with its hands pointing to 12:55."*
- **The picture is clean** with and without think mode. Drawing an exact time on clock hands is still hard for the model, though: neither picture shows 12:55 on the dial.
- **The reasoning does not stop by itself.** After the Explicit Prompt step it keeps repeating `in the upper-right area [x, y, x, y]` until the token budget runs out, without closing `</think>`. ComfyUI does exactly the same with this model, and the picture is still fine. A lower **most tokens of reasoning** was not measured; to keep the Explicit Prompt step, the budget has to reach it.
- **It is slower:** reading 1024 tokens of reasoning took 136 s against 29 s without it at 1024×1024, and the peak GPU memory went from 17.2 to 19.4 GiB.
- **Checked against ComfyUI:** for the same prompt ids, the keys and values the understanding tower produces match ComfyUI's.

> [!WARNING]
> **Don't end a prompt with `:` and a number.** The first think-mode test ended in *"... after 9:15"*. Forge Neo, like A1111, reads a prompt that ends in `:<number>` as *text:weight*, so the model got *"... after 9"* with weight 15 - CFG multiplied about fifteen times. The picture burned with or without think mode, and the reasoning, given 9 o'clock, worked out 9:00 + 3:40 = 12:40. Adding *"in the morning"* after the time fixed both. See [Troubleshooting](https://github.com/eduardoabreu81/sensenova-forge-neo/wiki/Troubleshooting#a-prompt-that-ends-in-a-number) and [Bloopers](https://github.com/eduardoabreu81/sensenova-forge-neo/wiki/Bloopers#the-clock-that-burned).
