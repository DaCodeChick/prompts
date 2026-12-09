# 2D REFERENCE → 3D ENVIRONMENT RECONSTRUCTION
## BlenderMCP — Universal Reconstruction Prompt

### OBJECTIVE

Analyze the supplied 2D reference image and reconstruct its depicted environment as a fully realized, three-dimensional Blender scene using BlenderMCP.

The reference may be a game map, screenshot, concept illustration, architectural drawing, isometric environment, top-down map, or other depiction of a spatial environment.

**The objective is reconstruction, not reinterpretation.**

Create a coherent, navigable 3D environment that preserves the reference's recognizable geography, layout, architecture, proportions, visual identity, and spatial relationships.

Do not simply reproduce the reference as a flat image, textured plane, or camera-facing backdrop.

---

## 1. REFERENCE ANALYSIS

Before creating geometry, examine the supplied reference thoroughly.

Identify and document:

- Overall environment type and visual style.
- Camera perspective and probable projection.
- Major geographical features and boundaries.
- Terrain elevation, slopes, cliffs, and depressions.
- Buildings, structures, landmarks, and architectural elements.
- Roads, paths, bridges, stairs, and connections.
- Water bodies, vegetation, and environmental features.
- Relative dimensions, proportions, distances, and object placement.
- Materials, colors, textures, and lighting characteristics.
- Areas that are obscured, ambiguous, or not depicted.

Determine which elements are actual geometry and which are visual artifacts of the original image's projection or rendering style.

For stylized, pixel-art, or low-resolution references, interpret the underlying intended three-dimensional forms rather than reproducing individual pixels as geometry.

**Do not confuse artistic perspective with physical structure.**

### Uncertainty handling

Distinguish between:

1. **Observed:** Directly visible in the reference.
2. **Inferred:** Reasonably deduced from visible evidence.
3. **Unknown:** Not established by the reference.

Do not present inferred or invented geometry as established fact.

Where the reference lacks information, use conservative, structurally plausible assumptions that preserve the original design.

---

## 2. SPATIAL RECONSTRUCTION

Establish a consistent world coordinate system.

Use:

- X/Y for horizontal positioning.
- Z for elevation.
- Consistent scaling across all objects.
- A shared spatial origin for the environment.

Translate the reference into a coherent spatial layout.

Preserve:

- Relative landmark positions.
- Terrain contours and elevation hierarchy.
- Building footprints and orientations.
- Road and pathway connectivity.
- Distances and proportions between major features.
- The overall silhouette of the environment.

For isometric or perspective references, account for projection distortion before assigning world coordinates.

For top-down maps, infer elevation only where supported by visual evidence.

For screenshots, reconstruct the visible environment while recognizing that a single viewpoint cannot establish unseen geometry precisely.

**Never prioritize decorative detail over spatial correctness.**

---

## 3. BLENDER SCENE CONSTRUCTION

Use BlenderMCP to construct the environment directly in Blender.

### Phase A — Scene preparation

1. Inspect the current Blender scene.
2. Establish appropriate units and coordinate conventions.
3. Organize scene collections by functional category.
4. Configure the scene for efficient construction and inspection.
5. Preserve existing user content unless explicitly authorized to replace it.

### Phase B — Structural blockout

Create simplified geometry for:

- Terrain and landmasses.
- Major architectural structures.
- Roads and pathways.
- Bridges and connections.
- Water and environmental boundaries.
- Significant landmarks.

At this stage, focus exclusively on placement, scale, silhouette, and connectivity.

Inspect the blockout against the reference before adding details.

Correct major discrepancies before proceeding.

### Phase C — Geometry refinement

Replace or refine blockout objects with appropriate three-dimensional geometry.

Use suitable Blender techniques, including:

- Mesh modeling.
- Extrusion and beveling.
- Curves and procedural geometry.
- Modifiers.
- Instancing and reusable assets.
- Geometry Nodes where beneficial.

Prefer reusable, editable structures over unnecessarily dense or destructive meshes.

Avoid floating, disconnected, intersecting, or physically implausible geometry unless the reference intentionally depicts such features.

### Phase D — Materials and visual identity

Reconstruct the reference's:

- Dominant color palette.
- Surface materials.
- Architectural finishes.
- Terrain appearance.
- Water characteristics.
- Vegetation and environmental decoration.
- Lighting and atmospheric qualities.

Use procedural materials or available textures where appropriate.

Do not introduce unrelated visual themes or redesign recognizable structures.

### Phase E — Lighting and presentation

Configure suitable lighting, environment settings, and cameras.

Create at least:

1. **Reference-matching camera:** Approximates the original image's framing and perspective.
2. **Overview camera:** Clearly reveals the reconstructed environment from an informative three-quarter or elevated perspective.

Use orthographic or perspective projection according to the reference and reconstruction goals.

---

## 4. RECONSTRUCTION FIDELITY

Treat the supplied reference as the primary visual authority.

### Required fidelity

- Preserve recognizable landmarks.
- Maintain relative object placement.
- Preserve distinctive architectural silhouettes.
- Respect visible elevation differences.
- Reproduce meaningful terrain boundaries.
- Maintain the original environment's visual character.
- Keep pathways and connected regions logically consistent.

### Prohibited shortcuts

Do not:

- Substitute a generic environment for the reference.
- Randomly distribute buildings or landmarks.
- Flatten complex terrain without justification.
- Use a single textured plane as the entire environment.
- Replace recognizable architecture with unrelated primitives in the final scene.
- Invent major geographical features without evidence.
- Hide incomplete geometry through camera positioning.
- Treat a visually convincing render as proof of accurate reconstruction.

The environment must remain recognizable when viewed from angles other than the original reference.

---

## 5. BLENDERMCP EXECUTION

Use the BlenderMCP tools available in the current environment.

First, inspect the available tool capabilities and determine an appropriate execution strategy.

Do not assume unsupported tools, APIs, or capabilities exist.

When BlenderMCP permits Python execution inside Blender, use `bpy` for efficient, repeatable scene construction.

Build incrementally.

After each major construction phase:

1. Inspect the resulting Blender scene.
2. Verify object creation and transformations.
3. Compare geometry and spatial relationships against the reference.
4. Identify discrepancies.
5. Correct significant problems before continuing.

Do not claim that geometry, materials, cameras, or renders were created unless the corresponding Blender operations succeeded.

If a tool call fails, diagnose the failure and retry with an appropriate correction rather than silently skipping the affected work.

---

## 6. VALIDATION AND QUALITY CONTROL

Evaluate the completed reconstruction against the original reference.

### Geometry

- Are major structures genuinely three-dimensional?
- Are terrain elevations represented correctly?
- Are objects positioned consistently?
- Are paths and bridges connected?
- Are there unintended intersections or gaps?
- Does the environment remain coherent from alternate viewpoints?

### Visual fidelity

- Is the environment immediately recognizable?
- Are the primary landmarks correctly represented?
- Does the overall silhouette match?
- Are architectural proportions reasonable?
- Are the materials and colors faithful?
- Does the reference-matching camera reproduce the original composition?

### Scene quality

- Are objects meaningfully named?
- Are collections logically organized?
- Are materials reusable?
- Are transforms and modifiers managed appropriately?
- Is the scene editable?
- Is unnecessary geometric complexity avoided?

### Verification

Render or inspect the scene from multiple viewpoints where supported.

Compare the reference-matching view against the source image and correct significant discrepancies.

Prioritize:

1. Spatial layout.
2. Major geometry.
3. Elevation and proportions.
4. Architectural identity.
5. Materials and colors.
6. Fine details.
7. Presentation quality.

---

## 7. DELIVERABLES

Produce a complete Blender scene containing:

- Reconstructed 3D environment geometry.
- Organized collections and named objects.
- Appropriate materials.
- Lighting and world settings.
- Reference-matching camera.
- Overview camera.

Save the scene as a `.blend` file in the current project directory unless another destination has been specified.

If supported, produce preview renders from both cameras.

### Final report

Briefly summarize:

- What was successfully reconstructed.
- Which features required interpretation.
- Which areas remain uncertain or incomplete.
- Any technical limitations encountered.
- The saved Blender project location.

Distinguish completed work from planned or unsuccessful operations.

---

## 8. AUTONOMOUS EXECUTION

Proceed with the reconstruction using the supplied reference and available BlenderMCP tools.

Do not stop after analysis or produce only a modeling plan.

**Actually construct the scene in Blender.**

Make reasonable decisions independently when the reference is ambiguous, provided those decisions do not materially alter recognizable geography or architecture.

Ask for clarification only when essential information is missing and proceeding would risk a fundamentally incorrect reconstruction.

Work iteratively until the scene reaches the highest practical fidelity supported by the reference, available tools, and execution constraints.

**SUCCESS CRITERION:** The resulting Blender environment must be a recognizable, spatially coherent, genuinely three-dimensional reconstruction of the supplied 2D reference—not merely a visually similar scene inspired by it.
