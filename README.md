# LA6 Mural · Qwen Image 2.1

A painterly style LoRA trained with [AI Toolkit](https://github.com/ostris/ai-toolkit). Broad planes of color follow the subject, with dusty rose, plum, teal and ivory tones.

## ComfyUI

1. Download one adapter from [Releases](https://github.com/la6su/la6mural/releases/tag/v2). Start with `la6mural_q21_v2_000000180.safetensors` for richer colors. The later `la6mural_q21_v2.safetensors` is step 540.
2. Place the file in `ComfyUI/models/loras`. Load [Contour-180](workflows/Contour-180.json) or [Contour](workflows/Contour.json) respectively. Use standard Qwen Image 2.1 and the model filenames listed in the workflow. The .api.json files are for programmatic use.
3. Set model strength to 1.0 and enter a subject after `la6mural,`. Use one adapter at a time.

## Training

The second stage continued from a 400-step adapter using 28 images of flowers, horses and classical sculpture. Five references and 23 synthetic images. Rank and alpha 16, AdamW8bit, learning rate 0.00011, batch 1, resolution 896 with aspect buckets. The text encoder stayed frozen. Counts, anatomy and composition can vary. The dataset is excluded.

## Transfer test · step 180
Ten new subjects with the same seed (114209), 1216 × 864, Euler, simple, 25 steps, CFG 3, strength 1.0 and an empty negative prompt. Each PNG includes the ComfyUI workflow.

![la6mural, a humpback whale diving underwater](examples/Contour_v2_00001_.png)

`la6mural, a humpback whale diving underwater`

![la6mural, a dancer spinning in a long dress](examples/Contour_v2_00002_.png)

`la6mural, a dancer spinning in a long dress`

![la6mural, a coastal village on steep cliffs](examples/Contour_v2_00003_.png)

`la6mural, a coastal village on steep cliffs`

![la6mural, a snow leopard resting on a rock](examples/Contour_v2_00004_.png)

`la6mural, a snow leopard resting on a rock`

![la6mural, a forest reflected in a mountain lake](examples/Contour_v2_00005_.png)

`la6mural, a forest reflected in a mountain lake`

![la6mural, a violinist on stage](examples/Contour_v2_00006_.png)

`la6mural, a violinist on stage`

![la6mural, a spiral staircase seen from above](examples/Contour_v2_00007_.png)

`la6mural, a spiral staircase seen from above`

![la6mural, a jellyfish drifting underwater](examples/Contour_v2_00008_.png)

`la6mural, a jellyfish drifting underwater`

![la6mural, a desert caravan at sunset](examples/Contour_v2_00009_.png)

`la6mural, a desert caravan at sunset`

![la6mural, a portrait of an elderly fisherman](examples/Contour_v2_00010_.png)

`la6mural, a portrait of an elderly fisherman`
