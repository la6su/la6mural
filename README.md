# LA6 Mural · Qwen Image 2.1

A painterly style LoRA trained with [AI Toolkit](https://github.com/ostris/ai-toolkit). Broad planes of color follow the subject, with dusty rose, plum, teal and ivory tones.

## ComfyUI

1. Download one adapter from [Releases](https://github.com/la6su/la6mural/releases/tag/v2). Start with `la6mural_q21_v2_000000180.safetensors` for richer colors. The later `la6mural_q21_v2.safetensors` is step 540.
2. Place the file in `ComfyUI/models/loras`. Load [Contour-180](workflows/Contour-180.json) or [Contour](workflows/Contour.json) respectively. Use standard Qwen Image 2.1 and the model filenames listed in the workflow. The .api.json files are for programmatic use.
3. Set model strength to 1.0 and enter a subject after `la6mural,`. Use one adapter at a time.

## Training

The second stage continued from a 400-step adapter using 28 images of flowers, horses and classical sculpture. Five references and 23 synthetic images. Rank and alpha 16, AdamW8bit, learning rate 0.00011, batch 1, resolution 896 with aspect buckets. The text encoder stayed frozen. Counts, anatomy and composition can vary. The dataset is excluded.
