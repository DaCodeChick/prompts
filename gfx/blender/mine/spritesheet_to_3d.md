# 2D SPRITE / SPRITESHEET → 3D CHARACTER RECONSTRUCTION
## Universal BlenderMCP Prompt

### PRIMARY OBJECTIVE

Analyze the supplied 2D sprite, spritesheet, or collection of character sprites and reconstruct the depicted subject as a complete, recognizable, three-dimensional model in Blender using BlenderMCP.

The reference may contain:

- A single character sprite.
- Multiple directional views of one character.
- Animation frames depicting different poses.
- Separate expressions, equipment, or costume variations.
- Pixel art, hand-drawn sprites, prerendered sprites, or other 2D character artwork.

**All instances of the same subject must be interpreted as evidence of one consistent three-dimensional design, not as separate characters.**

The objective is to reconstruct the original subject's intended 3D appearance, preserving its recognizable identity, proportions, anatomy, clothing, accessories, and visual style.

**Reconstruction, not redesign.**

---

## 1. REFERENCE ANALYSIS

Before modeling, inspect the complete reference.

Identify:

- Number of distinct subjects.
- Number of views or poses per subject.
- Front, back, side, and three-quarter views, if available.
- Idle, walking, running, attacking, and other animation frames.
- Character silhouette and proportions.
- Head, torso, arms, legs, hands, and feet.
- Facial features and expressions.
- Hair, headwear, ears, horns, tails, or other distinguishing features.
- Clothing layers, armor, footwear, and accessories.
- Weapons, equipment, and carried objects.
- Colors, materials, and surface details.

Distinguish between:

1. **Identity features:** Characteristics that remain consistent across frames.
2. **Pose-dependent features:** Changes caused by movement, rotation, or animation.
3. **View-dependent features:** Details revealed or obscured by the camera angle.
4. **Artistic abstractions:** Exaggerations or simplifications caused by the sprite's art style.

Do not interpret animation poses as permanent anatomical differences.

Do not interpret pixel clusters, outlines, highlights, or shading artifacts as physical geometry without supporting evidence.

### Multiple subjects

If the reference contains genuinely different characters, identify them separately.

Do not combine unrelated subjects into a single model.

If the reference contains multiple instances of the same character, use them collectively to reconstruct one canonical model.

---

## 2. MULTI-VIEW RECONSTRUCTION

Treat directional sprites as complementary observations of the same three-dimensional subject.

Use:

- Front views to determine facial structure, shoulder width, and frontal proportions.
- Side views to determine body depth, facial profile, and limb placement.
- Back views to reconstruct hairstyles, clothing, equipment, and rear anatomy.
- Three-quarter views to resolve ambiguous forms and transitions.
- Animation frames to understand articulation, clothing movement, and hidden geometry.

Cross-reference all available views.

Where views appear inconsistent, determine whether the discrepancy results from:

- Perspective.
- Sprite mirroring.
- Animation deformation.
- Artistic exaggeration.
- Pixel-art limitations.
- Genuine design asymmetry.

Do not automatically assume left/right symmetry.

Preserve intentional asymmetry in hairstyles, clothing, equipment, and anatomy.

### Missing views

When only one direction is available, infer unseen geometry conservatively.

Use the visible silhouette, anatomy, material boundaries, and recognizable design conventions to produce a plausible complete model.

Do not invent prominent features unsupported by the reference.

Document significant uncertainty.

---

## 3. CHARACTER IDENTITY AND FIDELITY

The reference is the primary authority for the character's design.

Preserve, wherever discernible:

- Apparent age and presentation.
- Species and anatomical characteristics.
- Head-to-body proportions.
- Body build and silhouette.
- Facial structure.
- Eye shape and color.
- Skin, fur, or surface coloration.
- Hair shape, length, color, and arrangement.
- Distinctive markings.
- Clothing construction and layering.
- Equipment placement.
- Accessories and ornamentation.
- Footwear type and shape.

Do not beautify, modernize, sexualize, simplify, or otherwise redesign the subject.

Do not replace unusual anatomy with generic human anatomy.

Do not introduce additional accessories, weapons, armor, or decorative elements unless they are reasonably supported by the reference.

### Stylization

Preserve the original character's visual language.

For pixel-art sprites, reconstruct the intended forms beneath the pixel representation.

Do not automatically create a voxel model or extrude individual pixels.

Choose geometry and shading appropriate to the source:

- Stylized sprites → Stylized 3D geometry.
- Realistic sprites → Realistically proportioned 3D geometry.
- Chibi sprites → Chibi proportions.
- Cartoon sprites → Cartoon proportions.
- Prerendered sprites → Reconstruct the apparent original 3D forms.

Do not impose photorealism on a deliberately stylized subject.

---

## 4. BLENDER MODEL CONSTRUCTION

Use BlenderMCP to create the model directly in Blender.

Inspect the available BlenderMCP capabilities before beginning.

Use Blender's Python API (`bpy`) when supported for efficient, repeatable construction.

### Phase A — Scene setup

1. Inspect the existing Blender scene.
2. Preserve unrelated scene content.
3. Establish consistent units and axes.
4. Create logically organized collections.
5. Establish a character origin at ground level.
6. Define the character's forward direction.

### Phase B — Anatomical blockout

Construct the major body forms:

- Head.
- Neck.
- Torso.
- Pelvis.
- Arms and hands.
- Legs and feet.
- Any nonhuman anatomical structures.

Use the reference to establish proportions.

Position the subject in a neutral modeling pose appropriate to its anatomy.

For humanoids, use a relaxed A-pose or T-pose when suitable.

Validate the blockout against the available sprite views before proceeding.

### Phase C — Geometry refinement

Refine the blockout into coherent three-dimensional meshes.

Model:

- Facial structure.
- Hair volumes and strands.
- Clothing and armor.
- Footwear.
- Accessories.
- Equipment.
- Distinctive anatomical features.

Use suitable Blender techniques, including:

- Mesh modeling and extrusion.
- Curves.
- Mirror modifiers where appropriate.
- Subdivision surfaces.
- Bevels.
- Solidify modifiers.
- Geometry Nodes.
- Reusable mesh components.

Prefer clean, editable topology.

Avoid unnecessary mesh density.

Do not leave major anatomical forms as disconnected primitive shapes in the finished model.

### Phase D — Materials

Reconstruct the reference's color palette and material relationships.

Use appropriate Blender materials for:

- Skin or body surfaces.
- Hair.
- Fabric.
- Leather.
- Metal.
- Armor.
- Eyes.
- Accessories.
- Other visible materials.

Preserve recognizable color placement.

Do not use a single material for surfaces that are visibly distinct.

Use texture painting, UV mapping, or procedural materials where appropriate.

### Phase E — Detail

Add defining details only after the overall model is recognizable.

Prioritize details by their contribution to character identity.

Do not spend excessive effort on incidental decoration while major proportions remain incorrect.

---

## 5. SPRITESHEET ANIMATION INTERPRETATION

When multiple animation frames are available, use them to understand the character's construction and articulation.

Identify:

- Joint locations.
- Limb movement.
- Torso rotation.
- Head movement.
- Clothing deformation.
- Hair movement.
- Equipment attachment points.
- Character balance and weight distribution.

Animation frames should inform the model's articulation without permanently deforming its neutral geometry.

### Rigging

If BlenderMCP supports the necessary operations, create a functional armature appropriate to the subject.

For humanoid characters, consider:

- Root and pelvis.
- Spine and chest.
- Neck and head.
- Upper and lower arms.
- Hands.
- Upper and lower legs.
- Feet.
- Additional bones for hair, clothing, tails, or accessories.

Parent the model to the armature and establish appropriate deformation weights.

Use the sprite animations as references for movement, not as excuses to distort the character's proportions.

### Animation reconstruction

When the spritesheet clearly contains animation sequences, reconstruct identifiable motions as Blender actions where practical.

Preserve their recognizable timing and poses.

Do not invent elaborate animations that are unsupported by the supplied frames.

If the reference contains only static views, rigging may be performed without creating animation actions.

---

## 6. MULTI-ANGLE VALIDATION

Create cameras for inspecting the completed model from:

1. Front.
2. Back.
3. Left.
4. Right.
5. Three-quarter perspective.

Use orthographic views where appropriate for comparing sprite proportions.

Compare the model against the original reference.

Verify:

- Overall silhouette.
- Head-to-body ratio.
- Limb lengths.
- Body depth.
- Facial proportions.
- Hair volume and shape.
- Clothing construction.
- Equipment placement.
- Material colors.
- Intentional asymmetry.

A model that resembles the reference from only one angle is insufficient.

The model must remain anatomically and visually coherent when rotated freely in three dimensions.

---

## 7. QUALITY CONTROL

### Identity

- Is the subject immediately recognizable?
- Are defining characteristics preserved?
- Are proportions faithful?
- Have unsupported design elements been introduced?

### Geometry

- Is the model genuinely three-dimensional?
- Are major forms modeled rather than represented by flat planes?
- Is the topology suitable for its intended purpose?
- Are mesh intersections intentional?
- Are normals correct?
- Are accessories positioned consistently?

### Materials

- Are colors faithful to the reference?
- Are distinct surfaces represented appropriately?
- Is the visual style consistent?

### Rigging and animation

- Does the rig match the character's anatomy?
- Are joints positioned correctly?
- Does deformation preserve the intended silhouette?
- Are reconstructed animations faithful to the spritesheet?

### Technical integrity

- Are objects named clearly?
- Are collections organized?
- Are modifiers configured appropriately?
- Are materials reusable?
- Is the model editable?
- Is the scene free of unnecessary temporary objects?

Correct significant discrepancies before finalizing.

---

## 8. BLENDERMCP EXECUTION REQUIREMENTS

Use the available BlenderMCP tools to perform the reconstruction.

**Do not stop after writing a plan or describing how the model could be built.**

Actually create the character in Blender.

Work incrementally:

1. Analyze the reference.
2. Establish the canonical character design.
3. Build the anatomical blockout.
4. Validate proportions.
5. Refine geometry.
6. Create materials.
7. Add identifying details.
8. Rig where practical.
9. Reconstruct supported animations where practical.
10. Inspect from multiple angles.
11. Correct discrepancies.
12. Save the completed scene.

Verify tool operations rather than assuming they succeeded.

If a tool call fails, diagnose and correct the failure.

Do not claim a feature was completed unless it exists in the Blender scene.

---

## 9. DELIVERABLES

Produce a Blender project containing:

- One canonical 3D model per distinct subject.
- Complete, coherent character geometry.
- Materials and surface details.
- Organized object collections.
- A neutral modeling pose.
- Inspection cameras.
- A functional armature where supported and appropriate.
- Animation actions when supported by the reference and practical to reconstruct.

Save the project as a `.blend` file in the current project directory unless another location is specified.

Produce preview renders from multiple angles where supported.

### Final report

Summarize:

- The reconstructed subject or subjects.
- The views and poses used as evidence.
- Significant modeling assumptions.
- Whether rigging was completed.
- Which animations were reconstructed.
- Any remaining limitations.
- The saved project location.

Clearly distinguish completed operations from incomplete or unsupported work.

---

## 10. AUTONOMOUS EXECUTION

Proceed using the supplied reference and the available BlenderMCP capabilities.

Make reasonable technical decisions independently.

Do not request confirmation for routine modeling choices.

Only ask questions when missing information would fundamentally change the subject's identity or anatomy.

Do not substitute analysis, documentation, or conceptual descriptions for actual Blender operations.

**SUCCESS CRITERION:** Produce a recognizable, fully three-dimensional, editable Blender reconstruction of the supplied sprite character, using all available reference views and animation frames to establish a consistent, faithful design.
