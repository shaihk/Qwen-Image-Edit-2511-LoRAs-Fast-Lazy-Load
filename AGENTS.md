## Learned User Preferences

- Prefer Hebrew for communication in this workspace.
- Do not pursue Shein/product-gallery image downloading; product capture should come from a browser extension that triggers a Playwright (or similar) screenshot, with the user marking the product region on screen so a crop plus the user photo is enough for garment-on-user / measurement model input.

## Learned Workspace Facts

- This repo is a local Qwen Image Edit Gradio app; local runs are steered toward FP8 layerwise loading so the Rapid-AIO transformer fits consumer GPU VRAM.
- Intended try-on input mapping for the existing multi-image edit flow: Picture 1 = user photo (output size), Picture 2 = cropped garment from the marked screenshot region.
