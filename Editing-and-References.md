# Editing and references

SenseNova-U1.6 edits pictures from an instruction: give it one or more pictures and say what to change. The pictures go into the prompt as references - the model reads them with its understanding tower, as it reads the text - and the new picture is drawn from scratch with them in view.

> [!NOTE]
> **Any seed works, also the one that made the picture.** Before version 0.3.0, an edit with the seed and size that had made its picture came out burned. If your edits look harsh or grainy, update the extension ([what happened](#why-some-edits-came-out-burned)).

## How to edit

1. Open **img2img** and put the picture to edit in.
2. Set **Width** and **Height** to the size you want, with the picture's aspect ratio. Edits came out clean from 1024×1024 to 2048×2048 in our tests; about 4 MP (2048×2048) is the size upstream uses.
3. Set **Denoising strength** to **1**, as upstream's editing does.
4. Write the change as the prompt: *"Make the mug glossy red and add a thin wisp of steam rising from it, keep everything else"*.
5. Keep the SenseNova-U1.6 preset (sensenova on an older Forge Neo): Euler, SenseNova, 50 steps, CFG 4, Shift 3 - upstream's editing defaults.
6. Generate. The image info shows `SenseNova references: 1`.

**More pictures:** open **ImageStitch Integrated** and add them. The img2img picture is **Image-1**, the ImageStitch pictures **Image-2**, **Image-3**, ... - with more than one picture the extension writes these labels before each one in the prompt, so name them the same way: *"Put the mug from Image-2 in the hands of the fisherman in Image-1"*.

**On reForge** the pictures go in reForge's own **Reference images** field, up to three, in txt2img; the rest is the same. See the README's [reForge](https://github.com/eduardoabreu81/sensenova-forge-neo#-reforge) section.

**Ordinary img2img:** turn off **Settings → Stable Diffusion → SenseNova → [SenseNova] Use the img2img picture as a reference image (editing)**. The picture is then only the starting point, as for other models.

## What happens to the pictures

- Each reference is resized - up or down, keeping its aspect ratio - to upstream's budget: about **4 MP each** for one or two pictures, **8 MP shared** by more, at least 0.25 MP each. **[SenseNova] Size of each reference image (megapixels)** sets a fixed size instead (0 = upstream's).
- The references are read with the prompt, so a new picture in img2img or ImageStitch is noticed and the prompt is read again.
- The negative pass of CFG is the references alone, without text, as upstream does; the negative prompt's text is not used.

## One reference: the climber

| | |
| :---: | :---: |
| ![A climber in a red tank top](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/climber-2048.jpg)<br><sub>Original, made by SenseNova with seed 42</sub> | ![The climber with a yellow top and a blue rope](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/edit-climber-2048-same-seed.jpg)<br><sub>*"Make her tank top bright yellow and the rope blue, keep everything else"*, seed 42 too</sub> |

Forge Neo, int8 checkpoint, 2048×2048, 50 steps, CFG 4, version 0.3.0.

## Two references: the player and the trophy

| | | |
| :---: | :---: | :---: |
| ![Image-1, a football player](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/player.jpg)<br><sub>Image-1</sub> | ![Image-2, a golden trophy](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/trophy.jpg)<br><sub>Image-2</sub> | ![The player lifts the trophy in a full stadium](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/edit-player-trophy.jpg)<br><sub>*"The man in Image-1 lifts the trophy from Image-2 above his head with both hands in a packed stadium at night, confetti falling, he shouts with joy"*</sub> |

Forge Neo, int8 checkpoint, 2048×2048, 50 steps, CFG 4, seed 42, version 0.3.0.

## One reference: the red mug

The edits from here to the posters were made with version 0.1.0, all with seed 42 - the seed that had made the mug and the fisherman, at 1024×1024. That is why the ones at 1024×1024 came out harsh and the ones at 2048×2048 clean.

| | | |
| :---: | :---: | :---: |
| ![Original mug](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/mug.jpg)<br><sub>Original, 1024×1024</sub> | ![Edit at 1024](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/edit-mug-1024.jpg)<br><sub>**Edit at 1024×1024** - 68 s<br>over-contrasted</sub> | ![Edit at 2048](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/edit-mug-2048.jpg)<br><sub>**Edit at 2048×2048** - 197 s<br>clean</sub> |
| ![Reference at 1 MP](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/edit-mug-1024-ref-1mp.jpg)<br><sub>1024×1024, reference at 1 MP - 36 s<br>over-contrasted</sub> | ![ComfyUI at 1024](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/edit-mug-1024-comfyui.jpg)<br><sub>**ComfyUI** at 1024×1024<br>over-contrasted too</sub> | ![ComfyUI at 2048](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/edit-mug-2048-comfyui.jpg)<br><sub>**ComfyUI** at 2048×2048<br>clean, like ours</sub> |

int8 checkpoint, 50 steps, CFG 4, seed 42, denoising strength 1. ComfyUI (commit `5f0d863`) ran the same int8 file with the reference in the prompt and the reference alone as the negative, euler / simple, 50 steps, CFG 4, seed 42. The mug turns glossy red with a wisp of steam in every picture; at 1024×1024 the whole scene gets harsh contrast, sharpened edges and saturated leaves. CFG normalization `global` at 1024×1024 looked the same as without it ([All Generations](https://github.com/eduardoabreu81/sensenova-forge-neo/wiki/All-Generations#edit-a-glossy-red-mug)).

## Two references: the mug in the fisherman's hands

| | | |
| :---: | :---: | :---: |
| ![Image-1](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/fisherman.jpg)<br><sub>Image-1 (img2img)</sub> | ![Image-2](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/mug.jpg)<br><sub>Image-2 (ImageStitch)</sub> | ![Edit at 2048](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/edit-fisherman-mug-2048.jpg)<br><sub>**Edit at 2048×2048** - 173 s<br>clean</sub> |

The composition comes out right at every size: correct hands holding the white mug of the reference. At 1024×1024, the size and seed that had made the fisherman, nothing we changed took the harsh contrast away - the seed was the one thing we did not change:

| Attempt at 1024×1024 | Result |
| --- | --- |
| CFG 4 (upstream's) | Over-contrasted |
| References at 1 MP | Over-contrasted, faster (44 s instead of 116 s) |
| CFG 2.5 | Over-contrasted, and the mug came out blue. The image info of this run records 1 reference instead of 2, so the mug picture may not have reached the model |
| CFG 1 | Ignores the edit: no mug |
| CFG normalization `global` | Over-contrasted |
| CFG normalization `channel` | Over-contrasted |
| Plain img2img over the over-contrasted edit (denoise 0.35, CFG 1, reference setting off) | Even harsher |

All the attempts, with their settings: [All Generations](https://github.com/eduardoabreu81/sensenova-forge-neo/wiki/All-Generations#edit-the-mug-in-the-fishermans-hands).

## Poster edits

| | |
| :---: | :---: |
| ![New background](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/edit-poster-snowy-street.jpg)<br><sub>*"Change the background to a snowy night street, keep the poster text"*</sub> | ![Fox on the poster](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/edit-poster-fox.jpg)<br><sub>*"Put the fox from Image-2 on the poster of Image-1, keep the poster text"*</sub> |

Both changes were made at 1024×1024 from the int8 poster (and the curled-up fox as Image-2); the poster's text is kept as it was, including the scrambled small lines it already had. Look closely and their contrast is a little harder than the poster's. Made with version 0.1.0.

## Why some edits came out burned

Until version 0.2.0 these pages blamed the 1024×1024 size. The cause was the **seed**.

A picture grows from random noise, and the seed and the size decide that noise. An edit made with the same seed and size as its picture started from the very noise that picture had grown from. The model took the match for detail and exaggerated it: harsh contrast, crunchy edges, black and white grain.

| Original, seed 42 | Edit with seed 43 | Edit with seed 42, before | Edit with seed 42, version 0.3.0 |
| :---: | :---: | :---: | :---: |
| ![The original at 1024×1024](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/climber-1024.jpg) | ![Clean edit with another seed](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/edit-climber-1024-seed-43.jpg) | ![Burned edit with the same seed](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/edit-climber-1024-same-seed-before.jpg) | ![Clean edit with the same seed](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/edit-climber-1024-same-seed.jpg) |
| ![The original at 2048×2048](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/climber-2048.jpg) | | ![Burned edit at 2048×2048](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/edit-climber-2048-same-seed-before.jpg) | ![Clean edit at 2048×2048](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/edit-climber-2048-same-seed.jpg) |

First row 1024×1024, second row 2048×2048: with the same seed the edit burned at both sizes, and with another seed it was clean at 1024×1024 too. int8, 50 steps, CFG 4; the first two edits of the first row were made on reForge, the others on Forge Neo.

Since version 0.3.0 the extension shuffles the starting noise of every edit, in an order that follows from the reference pictures:

- The same seed, settings and pictures still give the same edit.
- An edit does not match the one an older version made with the same seed.
- Pictures made from text alone do not change.

In ComfyUI the same seed burned the mug edit too: there, use another seed for the edit.
