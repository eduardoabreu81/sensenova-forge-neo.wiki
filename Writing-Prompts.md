# Writing prompts

SenseNova-U1.6 reads the prompt with a full 8B language model, so plain descriptive sentences work: say what is in the picture, how it looks and how it is shot. This page collects what the test prompts taught us; the pictures are in [Examples](https://github.com/eduardoabreu81/sensenova-forge-neo/wiki/Examples) and [All Generations](https://github.com/eduardoabreu81/sensenova-forge-neo/wiki/All-Generations).

## What the model receives

You do not need to add any special wording. The extension wraps your prompt the way upstream does: SenseNova-U1.6's own system message (an "image generation and editing assistant"), your text as the user's turn, and the request for an image. Reference pictures, when there are some, go into the same turn before your text.

Two things follow from upstream's system message:

- The language of the **text drawn in the picture** follows what the prompt asks for, not the language the prompt is written in; when the prompt does not say, the prompt's language is used.
- For edits, everything you do not mention is meant to be kept.

Protocol markers typed in the prompt (such as `<img>`) are read as plain text, not as instructions to the model. Spaces left around a removed `<lora:...>` tag do not change the prompt.

## Tips from the tests

- **Describe the scene and the shot:** subject, setting, light, lens. *"A white ceramic coffee mug on a light oak table next to a window, soft morning light, product photography."* came out clean at 1024×1024.
- **Put the exact text in the prompt.** *"A wooden shop sign that reads OPEN DAILY 9-5 in clean black letters on white paint, no other text."* came out exactly right; *"the exact title MIDNIGHT JAZZ and the date May 12"* too.
- **Busy text designs grow extra text.** On the poster the model added small lines under the date, and they came out scrambled at 50 steps; the turbo LoRAs left them out. The sign prompt said what the text is and *no other text*, and got exactly that.
- **Prefer poses that are easy to read.** *"A red fox curled up in fresh snow"* came out as a ball of fur in every format and in ComfyUI; *"A red fox standing ..., full body visible"* came out right in every format ([Bloopers](https://github.com/eduardoabreu81/sensenova-forge-neo/wiki/Bloopers#the-fox-that-curled-into-a-ball)).
- **Hands:** *"elegant hands with natural fingers"* in the ring prompt gave correct hands at 50 steps and with the 8-step LoRA.
- **Negative prompt:** leave it empty unless you need it. With reference pictures its text is not used at all.
- **Length:** up to 8192 tokens; the prompt box shows the count.
- **Don't end the prompt with `:` and a number** (a time like `9:15`, a ratio like `16:9`). Forge Neo reads a trailing `:15` as a prompt weight - for every model - so *"... after 9:15"* reaches the model as *"... after 9"* at weight 15 and the picture burns. Add words after it: *"9:15 in the morning"*, *"9:15 am"* ([Troubleshooting](https://github.com/eduardoabreu81/sensenova-forge-neo/wiki/Troubleshooting#a-prompt-that-ends-in-a-number)).
- **Prompts that need reasoning** - a calculation, a time, a count - can use [think mode](https://github.com/eduardoabreu81/sensenova-forge-neo/wiki/Self-Correction-and-Think-Mode#think-mode): on the clock prompt it worked out the right time.

## Prompts for edits

- Say what to change and that the rest stays: *"Make the mug glossy red and add a thin wisp of steam rising from it, keep everything else."*
- With several pictures, name them: the img2img picture is **Image-1**, the ImageStitch pictures are **Image-2**, **Image-3**, ... *"Put the mug from Image-2 in the hands of the fisherman in Image-1."* The extension labels the pictures the same way in the prompt.
- More in [Editing and References](https://github.com/eduardoabreu81/sensenova-forge-neo/wiki/Editing-and-References).

## Every tested prompt

| Prompt | Size | Result |
| --- | --- | --- |
| A red fox standing in fresh snow at dawn, looking at the camera, full body visible, soft golden backlight, shallow depth of field, wildlife photography. | 2048×2048 | Right in all six formats |
| A red fox curled up in fresh snow at dawn, soft golden backlight, shallow depth of field. | 2048×2048 | A ball of fur in every format |
| Create a concert poster with the exact title MIDNIGHT JAZZ and the date May 12. | 2048×2048 | Title and date right; extra small text scrambled at 50 steps |
| Fashion editorial photo of a young woman posing as a model, gazing at the sparkling diamond wedding ring on her left hand, raised near her face, elegant hands with natural fingers, soft studio light, 85mm lens, high detail. | 1536×2048 | Correct hands at 50 and 8 steps |
| A white ceramic coffee mug on a light oak table next to a window, soft morning light, product photography. | 1024×1024 | Clean |
| Studio portrait of an elderly fisherman with a white beard and a yellow raincoat, soft window light, 85mm lens. | 1024×1024 | Clean |
| A wooden shop sign that reads OPEN DAILY 9-5 in clean black letters on white paint, no other text. | 1024×1024 | Exact text |
| A wall clock showing the time three hours and forty minutes after 9:15 | 1024×1024 | Burned: the trailing `:15` became a weight |
| A wall clock showing the time three hours and forty minutes after 9:15 in the morning | 1024×1024 | Clean, with and without think mode; the hands do not show 12:55 |
