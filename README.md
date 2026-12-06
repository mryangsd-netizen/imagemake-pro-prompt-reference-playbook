# ImageMake Technical Workflow Guide & Prompt Playbook

## Problem & Quick Reference

When editing images or generating text-to-image content, the core challenge is controlling output quality and consistency without manual trial-and-error. [ImageMake](https://imagemake.pro/) provides a hosted workspace where you input prompts, select a model, and see credit costs before generating. This playbook covers structured prompt patterns and an iteration checklist for reproducible results.

## Workspace Capabilities & Input Modes

ImageMake supports two primary input modes, each with distinct controls:

| Mode | Input Type | Key Controls | Credit Cost Display |
|------|------------|--------------|---------------------|
| Text-to-Image | Plain text prompt | Model selector, aspect ratio, negative prompt | Shown before generation |
| Reference Edit | Image upload + prompt | Reference image, edit strength, mask region | Shown before generation |

Both modes allow model switching via the grok-imagine interface. The credit cost is always visible before you confirm.

## Structured Prompt Patterns

Use these templates to build consistent prompts. Replace bracketed terms with your specifics.

### Pattern 1: Subject-Focused Portrait
```markdown
Subject: [young woman with freckles, red hair]
Action: [looking directly at camera, slight smile]
Camera Framing: [close-up, eye-level]
Lighting/Timing: [soft golden hour light, warm tones]
Negative Prompt: [blurry, distorted face, extra limbs]
Iteration Note: Increase "soft" in lighting for smoother skin; reduce negative prompt if face becomes too generic.
```

### Pattern 2: Environmental Scene
```markdown
Subject: [abandoned library, dusty shelves]
Action: [sunlight streaming through broken window]
Camera Framing: [wide angle, low perspective]
Lighting/Timing: [dramatic contrast, morning light]
Negative Prompt: [modern furniture, people, clean surfaces]
Iteration Note: Add "overgrown vines" to subject if scene feels empty; adjust contrast with lighting cue.
```

### Pattern 3: Reference-Based Edit
```markdown
Subject: [uploaded product photo, e.g., white sneakers]
Action: [change background to desert landscape]
Camera Framing: [same as reference, three-quarter view]
Lighting/Timing: [match reference lighting, add warm sunset glow]
Edit Strength: [0.7 on a 0-1 scale]
Iteration Note: Lower edit strength (0.5) if product details warp; increase (0.9) if background doesn't blend.
```

## Review & Iteration Checklist

Before exporting, run these checks:

- **Subject Integrity**: Does the main subject match the prompt? Check for missing limbs, distorted faces, or unintended objects.
- **Lighting Consistency**: Is the lighting cue reflected in shadows and highlights? Compare with reference if used.
- **Negative Prompt Compliance**: Are unwanted elements (e.g., blur, extra limbs) absent? If not, strengthen negative prompt.
- **Credit Cost Check**: Was the displayed credit cost acceptable? Adjust model or resolution if over budget.
- **Export Quality**: Is the image resolution sufficient for your use case? Regenerate with higher resolution if needed.

## Access & Documentation

Start generating at [ImageMake](https://imagemake.pro/). For pricing and credit plans, see [https://imagemake.pro/pricing](https://imagemake.pro/pricing). The workspace supports model switching and cost previews before any generation.
