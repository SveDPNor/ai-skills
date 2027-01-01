---
name: image-optimization-gemini
description: Analyze, review, optimize or upscale images. Use when the user asks for image optimization, quality improvement, upscaling, DPI improvement, analysis, restoration, or an improved version of an image.
---
# Image Optimization and Enhancement

Analyzes the technical and visual quality of an image, gives structured feedback in the user's language, and guides upscaling, noise reduction, DPI assessment and export.

## When to use this skill

Use this skill when the user asks for:

- Analysis and feedback on image quality, composition, pixel dimensions, size or lighting.
- Optimization, upscaling or restoration of an image.
- Improvement of detail, sharpness, color, contrast or DPI for print or digital use.
- Removal of noise, blur, compression artifacts or poor lighting.

## Procedure

### Step 1: Analyze the image and give feedback

Always run the script check as the first gate, before you write pixel dimensions, DPI, print size or metadata table values:

- **Metadata and script check (mandatory gate):** When a file or Python interpreter environment is available, always run a Python script (e.g. Pillow `Image.open`, `im.format`, `im.mode`, `im.size`, `im.info`, `im.getexif()`) as the first step of the turn to read the actual file name and format, color mode, pixel dimensions and EXIF/JFIF density, and to calculate the print size at 300 DPI. Do not put an estimated DPI or print size in the table before the script has run. If the interpreter is not available in the turn, state only that the metadata could not be verified.
- **Technical quality:** Focus, sharpness, noise, compression artifacts, grain, exposure and color balance.
- **Composition and crop:** Framing, leading lines, balance and distracting elements.
- **Light and contrast:** Shadows, highlights, dynamic range and color saturation.
- **DPI, pixels and use:** State the pixel dimensions verified by the script, calculate the actual DPI if printing is requested, and give the maximum recommended print size at 300 DPI.
- **Action list:** List concrete improvements.

### Step 2: Optimize and upscale

Use image generation or editing tools to create an improved version based on the analysis:

- Preserve identity, facial features, text and the main content of the original.
- Reduce noise, JPEG artifacts and blur, and balance light and contrast naturally.
- Upscale the resolution to suit the target (screen or print), and state that image generation alone does not guarantee an exact file DPI without a metadata or export check.

#### Realistic images (avoiding a plastic look)

When the user asks for realistic portraits or images, or says the result looks "plastic", "smooth" or "fake":

- **Iterative fine-tuning:** Make small, step-by-step adjustments instead of one strong beauty or smoothing pass that overrides the original.
- **Keep skin texture and irregularities:** Keep pores, fine lines, scars and creases, stubble and uneven skin tone. Avoid AI smoothing, beauty filters and waxy shine.
- **Natural eyes and hair:** Keep natural reflections in the eyes without excessive sharpening, and keep loose strands, uneven density and texture in beard and clothing.
- **Neutral color and light balance:** Avoid studio or HDR gloss, artificial color separation and oversaturation. Keep contrast and shadows consistent with the original light direction.
- **Identity check:** After each round, verify that facial proportions, expression and crop still match the source.

### Step 3: Summarize and save source files

- Show the result and summarize the changes made.
- State the recommended print size at 300 DPI.
- Save an editable source file (for example `.psd` or a project file) next to the exported files in the project folder.

## Pitfalls to avoid

- Do not give an estimated DPI or print size as table values before the Python script has run (or without saying that the interpreter was unavailable).
- Do not change a person's identity or the main content without explicit instruction.
- Avoid excessive HDR, oversaturation and a plastic look.
- Do not invent exact pixel dimensions or file DPI when file metadata is not available. State the uncertainty clearly.
