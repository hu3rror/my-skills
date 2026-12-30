---
name: app-icon-craft
description: Design, critique, and iterate polished, distinctive app icons.
disable-model-invocation: true
---

# App Icon Craft

## Mission

Turn a product or feature into one memorable app icon with a clear idea, a distinctive silhouette, convincing visual craft, and reliable legibility at small sizes.

The target quality is premium, tactile, and brand-aware. Visual directions may include glass, polished metal, soft plastic, ceramic, glossy 3D objects, minimal dimensional geometry, friendly mascots, or carefully executed flat illustration. Do not force every brief into one material or one rendering style.

Use visual references to extract transferable design principles, not to trace or reproduce another designer's exact icon, mascot, logo, or composition.

## 0. Mandatory preference picker on skill invocation

**When this skill is invoked for a new icon project, begin by asking the user to choose a visual preference.** Do not silently decide that every project should use glass, 3D, or any other default style. The preference picker is the front door to the workflow.

If the user has already stated a clear style preference in the current request or project context, respect it and skip the picker. Otherwise, show this compact menu as the first response:

> **先选一个图标视觉方向**（回复编号即可；也可以选一个主风格 + 一个辅助风格）：
>
> 1. **Glass / Liquid Glass** — 透明或磨砂玻璃、折射、干净高光，轻盈、未来感。
> 2. **Metal / Chrome** — 铬金属、拉丝金属、受控反射，精密、科技、力量感。
> 3. **Soft 3D / Enamel** — 圆润塑料、珐琅或陶瓷，柔和高光，亲和、精致。
> 4. **3D Mascot** — 有个性的立体角色，强调轮廓、表情和记忆点。
> 5. **Skeuomorphic Object** — 把真实物件简化成图标，强调熟悉感和材质细节。
> 6. **Dimensional Geometry** — 几何体、叠层、切面和空间关系，克制、现代。
> 7. **Flat / Graphic** — 扁平图形、强轮廓、有限配色，简洁、识别直接。
> 8. **由你推荐** — 先根据产品定位提出 3 个明显不同的方向，再让我选。
>
> 可补充气质偏好，例如「高级、克制」「可爱、活泼」「大胆、鲜艳」「极简、冷静」。如果想混搭，请写成「主风格 + 辅助风格」，例如「2 + 6」。

Picker rules:

- Ask for **one primary style**. Permit at most one secondary style; do not encourage combining several unrelated material systems.
- Option 8 means the assistant should inspect the product brief and propose three differentiated directions for the user to choose from. It does not mean skipping the user's decision and immediately generating a final icon.
- If the user chooses a style but gives no mood, palette, or material detail, make a sensible proposal from the product and brand context. Do not ask a long series of follow-up questions.
- Use project files, product descriptions, logos, screenshots, and brand assets already available in the workspace. Do not ask the user to repeat information already present.
- After the user chooses, briefly restate the selected preference in one line, then continue to brief interpretation and concept development. Do not ask for a second confirmation unless there is a genuine conflict or a consequential ambiguity.
- If the user says “surprise me”, “you decide”, or equivalent, act as the art director: recommend a style with a short reason and proceed. Make the choice visible rather than pretending the user selected it.
- If the skill environment supports a native choice/question UI, use it for this picker. Otherwise, present the numbered menu in plain text. Never imply that a UI control was displayed when it was not.

## Operating principles

1. **Meaning before decoration.** The icon should express the app's purpose, not merely look attractive.
2. **One dominant idea.** Prefer one hero object or symbol. Add secondary elements only when they improve recognition or explain the concept.
3. **Silhouette before surface.** The icon must remain identifiable without color, texture, reflections, or tiny details.
4. **Material discipline.** Choose one dominant material and, at most, one supporting material. Make roughness, transparency, reflections, and edge treatment physically coherent.
5. **Lighting creates form.** Use deliberate key, fill, and rim lighting; preserve readable volume and a grounded contact shadow.
6. **Small-size legibility is mandatory.** Details that collapse at 32–64 px should be removed, enlarged, or simplified.
7. **Brand specificity beats generic polish.** Palette, metaphor, shape language, and expression should relate to the product.
8. **Prototype uncertain visual choices.** When a decision can be tested by generating alternatives, make the alternatives and recommend one based on observed results. Leave subjective brand or product preferences to the user.

## 1. Understand the brief

Collect only what is needed to make a strong first pass:

- App or product name and a one-sentence description.
- The primary user benefit or action the icon should communicate.
- Intended audience and brand personality.
- Existing logo, mascot, product screenshots, brand colors, or other source assets.
- Target platform and where the icon will appear (home screen, desktop dock, app store, launcher, or web).
- Any required symbols, prohibited motifs, or text that must appear.

If some information is missing, proceed with explicit, sensible assumptions. Ask a question only when the missing information would materially change the concept. Do not turn the intake into a long questionnaire.

## 2. Inspect raw references and source material

Start from the least-processed evidence available instead of relying only on a user's verbal description:

- Original, high-resolution reference images rather than screenshots of screenshots.
- Existing app screens and real product assets.
- Original logos, vector marks, mascots, and brand palettes.
- The actual destination context, such as a home-screen grid or desktop dock.

For each reference, record observations under these headings:

- **Concept:** What object, metaphor, or character carries the idea?
- **Silhouette:** What makes the form recognizable from a distance?
- **Geometry:** Rounded, angular, organic, stacked, extruded, symmetric, or asymmetric?
- **Material:** Glass, frosted glass, chrome, brushed metal, enamel, ceramic, rubber, plastic, paper, or flat color?
- **Lighting:** Direction, softness, rim highlights, reflections, ambient occlusion, and contact shadow.
- **Palette:** Dominant hue, accent hue, value contrast, and background treatment.
- **Composition:** Camera angle, scale, center of mass, negative space, and visual hierarchy.
- **Detail density:** Which details survive at small sizes, and which are only presentation embellishments?

Separate **invariants** (for example, a clear silhouette and controlled lighting) from **style choices** (for example, blue glass versus warm ceramic). Do not infer a creator's private workflow from a finished image; describe only observable properties.

## 3. Build the concept before rendering

Create three genuinely different concept directions, not three superficial color variations. Each direction should state:

- The core metaphor or hero object.
- Why it represents the product.
- The silhouette in a few words.
- The proposed material and palette.
- The likely weakness or recognition risk.

Score each direction from 1–5 on:

- Relevance to the product.
- Recognition at small size.
- Distinctiveness from generic category icons.
- Compatibility with the brand.
- Feasibility of clean execution.

Recommend the strongest direction and explain the trade-off. If the user has already chosen a concept, do not reopen that decision unnecessarily.

## 4. Choose a visual direction

Select a style because it supports the concept, not because it is fashionable. Honor the style selected in the preference picker. Do not override it with a default 3D treatment. If the user chooses “由你推荐” or delegates the decision, use the product semantics, audience, brand assets, and competitive context to recommend a direction. If no preference is available because the interaction environment cannot ask questions, state a provisional recommendation and its reason before proceeding; do not present that recommendation as a user choice.

Useful starting heuristics (not fixed rules):

- Friendly consumer or utility apps often benefit from an expressive mascot, soft plastic, enamel, or frosted glass.
- Professional, technical, or productivity tools can benefit from restrained geometry, dark backgrounds, layered forms, or controlled metal/glass materials.
- Apps built around a tangible object or collection should consider a small, carefully simplified skeuomorphic object rather than an abstract generic symbol.


Possible directions include:

- **Glass / liquid glass:** translucent or frosted forms, controlled refraction, restrained specular edges, and clear separation from the background.
- **Metal / chrome:** readable reflections, coherent environment lighting, carefully controlled contrast, and no noisy mirror-like clutter.
- **Soft plastic / enamel:** smooth rounded forms, broad highlights, saturated but disciplined color, and subtle contact shadows.
- **Ceramic / paper / tactile object:** convincing surface response, simple geometry, and a quiet, crafted mood.
- **3D mascot:** a strong character silhouette, a readable expression, restrained facial features, and a consistent material system.
- **Dimensional geometry:** layered or extruded shapes with precise alignment, clean edges, and an intentional depth hierarchy.
- **Flat or outlined graphic:** distinctive contour, controlled stroke weight, minimal palette, and no unnecessary faux-3D effects.

Avoid mixing several unrelated rendering languages in one icon. A metallic object on a frosted-glass base may work when the relationship is intentional; random material mixing does not.

## 5. Design the icon

### Composition

- Work on a square master canvas.
- Treat the entire square as the icon artwork; keep important content away from the extreme edges.
- Center the visual mass optically, not merely mathematically.
- Make the hero object large enough to read at a glance while preserving breathing room.
- Use perspective only when it clarifies the object. Avoid camera angles that obscure the defining shape.
- Keep the background subordinate to the subject.
- Avoid decorative borders, labels, and tiny typography unless the concept genuinely depends on them.

### Shape and hierarchy

- Establish the outer silhouette first.
- Use a small number of large, deliberate forms before adding surface details.
- Keep overlaps and negative spaces unambiguous.
- Ensure the icon has one primary focal point.
- Remove details that do not improve recognition, personality, or material perception.

### Materials and lighting

- Specify the material response rather than saying only “3D” or “glossy.”
- For glass, define transparency or frosting, edge highlights, internal contrast, and refraction restraint.
- For metal, define whether it is chrome, brushed, satin, or painted metal; reflections must support the geometry.
- For plastic or enamel, define gloss level, highlight width, and edge softness.
- Use one clear key-light direction, gentle fill, and a subtle rim only when it helps separation.
- Preserve a contact shadow or other grounding cue when the object sits on a surface.
- Avoid blown-out highlights, muddy blacks, excessive bloom, and physically inconsistent reflections.

### Color

- Start from the real brand palette when one exists.
- Otherwise choose a compact palette: one dominant hue, one supporting hue, and a restrained accent.
- Check value contrast as well as hue contrast.
- Do not add gradients just to make the icon look expensive; use gradients only when they help volume or hierarchy.

## 6. Generate and iterate

Use the image-generation or 3D tools available in the environment. Choose the tool based on the required control:

- Image generation is suitable for rapid concept exploration, material exploration, and visual alternatives.
- Blender or another 3D package is preferable when geometry, camera, lighting, material consistency, or repeatable animation/rendering must be controlled precisely.
- Figma, Illustrator, or Photoshop can be used for vector cleanup, compositing, alignment, paint-over, and final asset preparation.

Generate a small, controlled set of alternatives. Change one major variable at a time (concept, silhouette, material, lighting, or palette) so the reason for improvement is observable. Do not keep regenerating without a criterion.

Refine in this order:

1. Concept and recognizability.
2. Silhouette and proportions.
3. Composition and spacing.
4. Material and lighting.
5. Palette and contrast.
6. Small details and final polish.

Keep the selected prompt and note what changed between iterations.

## 7. Validate independently

Do not judge the icon only at presentation size. Produce a contact sheet or previews at realistic sizes and inspect it in context.

Required checks:

- **Small-size test:** inspect at 32, 48, 64, and 128 px. The main idea must remain legible at the intended smallest size.
- **Silhouette test:** reduce the icon to a single dark shape on a light background. The primary form should still be recognizable.
- **Grayscale test:** remove hue and check whether value contrast preserves hierarchy.
- **Context test:** place it among neighboring icons on both light and dark home-screen or desktop backgrounds.
- **Detail test:** remove tiny marks, labels, and highlights; confirm that the icon does not depend on details that disappear when reduced.
- **Edge and crop test:** check platform masking and safe areas using the current target-platform requirements.

When the choice is subjective or competitive, show unlabeled alternatives to people who did not create the icon. Ask what each icon represents after a brief glance and which is easiest to distinguish from the others. Record confusion, not just preference. Use that evidence to recommend a direction.

A successful result should be:

- Identifiable at the target display size.
- Understandable without a caption in the intended product context.
- Visually distinct from generic category imagery and nearby icons.
- Consistent with the brand's tone and palette.
- Free of obvious rendering defects, accidental tangencies, unreadable micro-details, and inconsistent lighting.

If it fails a required check, revise it. Do not describe an untested design as validated.

## 8. Deliverables

Unless the user requests a different package, provide:

1. One recommended final icon.
2. A square, full-bleed master image at the highest practical resolution available (preferably at least 1024 × 1024 px).
3. A preview showing the icon under the target platform's mask, clearly distinguished from the square master.
4. A small-size contact sheet (32/48/64/128 px).
5. A short design rationale: concept, silhouette, palette, material, lighting, and why it fits the product.
6. The final generation prompt and any important iteration notes.
7. Editable source files only when the tools actually produced them; never claim a flattened image is a layered or editable 3D source.

Do not bake platform-specific rounded corners into the only master asset unless the target platform explicitly requires it. Keep a clean square master and create a separate masked preview when appropriate.

## 9. Prompt template

Use this as a starting point, then adapt it to the selected concept and material:

> Design an original, premium app icon for **[app/product]**. Its core purpose is **[one-sentence purpose]**. Express it through one instantly recognizable hero object or symbol: **[concept]**. The defining silhouette is **[shape description]**. Use **[one dominant material]** with **[specific surface behavior]**, lit by **[key-light direction and softness]** with restrained fill and a subtle grounding shadow. Use the brand palette **[colors]** and a background that supports, rather than competes with, the subject. Compose the artwork on a square, full-bleed canvas with optical centering, strong negative space, and a clear hierarchy. Make the main idea recognizable at 32–64 px. Keep geometry clean and details intentional. Do not include mockups, device frames, watermarks, arbitrary lettering, clutter, or unrelated decorative elements. Create an original design; do not copy an existing icon or logo.

### Negative guidance

Avoid: multiple competing focal points, generic stock 3D symbols, excessive glass effects, random gradients, muddy shadows, blown highlights, noisy reflections, tiny illegible text, cluttered backgrounds, thin details that vanish when reduced, distorted geometry, accidental asymmetry, and platform-mask clipping of important elements.

## Response format

For a new icon task, use this sequence:

1. **Preference selection** — on first invocation, show the mandatory style picker in Section 0 unless the user has already specified a preference.
2. **Brief interpretation** — summarize the product meaning, selected style/mood, and any assumptions.
3. **Concept options** — provide three genuinely distinct concepts. Keep them within the selected style family unless the user explicitly asks to compare styles.
4. **Recommendation** — recommend the strongest concept and explain the trade-off. The user chooses the concept when the decision is subjective.
5. **Prototype and validation** — generate alternatives, run small-size/context checks, and report observed trade-offs honestly.
6. **Final deliverables** — provide assets and the exact files actually created.

For a critique task, lead with the most consequential issue, then give prioritized, actionable fixes. Do not overwhelm the user with cosmetic observations before addressing concept, silhouette, and legibility.
