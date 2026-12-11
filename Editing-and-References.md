# Editing and references

SenseNova-U1.6 edits pictures from an instruction: give it one or more pictures and say what to change. The pictures go into the prompt as references - the model reads them with its understanding tower, as it reads the text - and the new picture is drawn from scratch with them in view.

> [!IMPORTANT]
> **Use an output of about 4 megapixels (2048×2048) for edits.** At 1024×1024 edits come out over-contrasted - in ComfyUI too, so it is the model, not the extension.

## How to edit

1. Open **img2img** and put the picture to edit in.
2. Set **Width** and **Height** to 2048 (or another size of about 4 MP with the picture's aspect ratio).
3. Set **Denoising strength** to **1**, as upstream's editing does.
4. Write the change as the prompt: *"Make the mug glossy red and add a thin wisp of steam rising from it, keep everything else"*.
5. Keep the SenseNova-U1.6 preset (sensenova on an older Forge Neo): Euler, SenseNova, 50 steps, CFG 4, Shift 3 - upstream's editing defaults.
6. Generate. The image info shows `SenseNova references: 1`.

**More pictures:** open **ImageStitch Integrated** and add them. The img2img picture is **Image-1**, the ImageStitch pictures **Image-2**, **Image-3**, ... - with more than one picture the extension writes these labels before each one in the prompt, so name them the same way: *"Put the mug from Image-2 in the hands of the fisherman in Image-1"*.

**Ordinary img2img:** turn off **Settings → Stable Diffusion → SenseNova → [SenseNova] Use the img2img picture as a reference image (editing)**. The picture is then only the starting point, as for other models.

## What happens to the pictures

- Each reference is resized - up or down, keeping its aspect ratio - to upstream's budget: about **4 MP each** for one or two pictures, **8 MP shared** by more, at least 0.25 MP each. **[SenseNova] Size of each reference image (megapixels)** sets a fixed size instead (0 = upstream's).
- The references are read with the prompt, so a new picture in img2img or ImageStitch is noticed and the prompt is read again.
- The negative pass of CFG is the references alone, without text, as upstream does; the negative prompt's text is not used.

## One reference: the red mug

| | | |
| :---: | :---: | :---: |
| ![Original mug](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/mug.jpg)<br><sub>Original, 1024×1024</sub> | ![Edit at 1024](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/edit-mug-1024.jpg)<br><sub>**Edit at 1024×1024** - 68 s<br>over-contrasted</sub> | ![Edit at 2048](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/edit-mug-2048.jpg)<br><sub>**Edit at 2048×2048** - 197 s<br>clean</sub> |
| ![Reference at 1 MP](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/edit-mug-1024-ref-1mp.jpg)<br><sub>1024×1024, reference at 1 MP - 36 s<br>over-contrasted</sub> | ![ComfyUI at 1024](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/edit-mug-1024-comfyui.jpg)<br><sub>**ComfyUI** at 1024×1024<br>over-contrasted too</sub> | ![ComfyUI at 2048](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/edit-mug-2048-comfyui.jpg)<br><sub>**ComfyUI** at 2048×2048<br>clean, like ours</sub> |

int8 checkpoint, 50 steps, CFG 4, seed 42, denoising strength 1. ComfyUI (commit `5f0d863`) ran the same int8 file with the reference in the prompt and the reference alone as the negative, euler / simple, 50 steps, CFG 4, seed 42. The mug turns glossy red with a wisp of steam in every picture; at 1024×1024 the whole scene gets harsh contrast, sharpened edges and saturated leaves. CFG normalization `global` at 1024×1024 looked the same as without it ([All Generations](https://github.com/eduardoabreu81/sensenova-forge-neo/wiki/All-Generations#edit-a-glossy-red-mug)).

## Two references: the mug in the fisherman's hands

| | | |
| :---: | :---: | :---: |
| ![Image-1](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/fisherman.jpg)<br><sub>Image-1 (img2img)</sub> | ![Image-2](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/mug.jpg)<br><sub>Image-2 (ImageStitch)</sub> | ![Edit at 2048](https://raw.githubusercontent.com/wiki/eduardoabreu81/sensenova-forge-neo/media/edit-fisherman-mug-2048.jpg)<br><sub>**Edit at 2048×2048** - 173 s<br>clean</sub> |

The composition comes out right at every size: correct hands holding the white mug of the reference. At 1024×1024 every attempt came out over-contrasted:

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

Both changes were made at 1024×1024 from the int8 poster (and the curled-up fox as Image-2); the poster's text is kept as it was, including the scrambled small lines it already had. Look closely and they have some of the same harsher contrast as the other 1024×1024 edits.

## Why 1024×1024 comes out over-contrasted

We do not know the cause inside the model. What the tests show:

- It happens in ComfyUI too, with the same file, prompt, steps, CFG and seed, and both are clean at 2048×2048: it is the model's behavior at that size, not a bug of the port.
- Upstream's editing example resizes references to about 4 MP and generates at about 4 MP - the size where the edits are clean.
- Smaller references, lower CFG, CFG normalization and an img2img pass over the result did not fix it.

So: **edit at about 4 MP.** If you need a 1024×1024 result, edit at 2048×2048 and downscale.
