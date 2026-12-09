# MULTI-ENTITY 2D SPRITESHEET → 3D RECONSTRUCTION
## Universal BlenderMCP Master Prompt

### PRIMARY OBJECTIVE

Analyze the supplied 2D spritesheet or collection of sprite references and reconstruct every identifiable, distinct three-dimensional entity using BlenderMCP.

The reference may contain any combination of:

- Multiple characters or creatures.
- Bosses and multipart enemies.
- Humanoid and nonhumanoid subjects.
- Multiple directional views.
- Animation frames and pose variations.
- Detachable or independently animated components.
- Weapons, armor, equipment, and accessories.
- Alternate forms or transformations.
- Visual effects and environmental objects.
- Repeated instances of the same entity.

**The objective is to identify, reconstruct, and organize the actual entities represented by the sprites—not to create a separate 3D object for every visible sprite.**

The resulting Blender scene must contain recognizable, coherent, genuinely three-dimensional models of the identified entities.

**Reconstruct, do not redesign.**

---

# 1. REFERENCE INSPECTION

Before creating geometry, inspect the entire reference image.

Determine:

- Image dimensions and layout.
- Number and arrangement of sprite groups.
- Visual boundaries between groups.
- Repeated character designs.
- Directional variations.
- Animation sequences.
- Apparent relationships between subjects.
- Differences in scale and resolution.
- Transparency and background colors.
- Non-sprite content such as labels, watermarks, or credits.

Do not assume the sheet follows a conventional grid.

Sprites may be arranged irregularly, overlap, or occupy different amounts of space.

Treat layout as organizational evidence, not proof of entity identity.

## Sprite classification

Classify each meaningful sprite or group as one of the following:

1. **Independent entity:** A distinct character, creature, object, or structure.
2. **Alternate view:** Another perspective of an already identified entity.
3. **Animation frame:** A different pose or state of the same entity.
4. **Component:** A physical part belonging to a larger entity.
5. **Accessory:** Equipment or another object associated with an entity.
6. **Alternate form:** A transformation or substantially different configuration of an entity.
7. **Visual effect:** A nonphysical or transient graphical element.
8. **Uncertain:** Insufficient evidence to classify reliably.

A single entity may appear dozens of times.

A single sprite may depict several entities or components.

**Sprite count must never be used as entity count.**

---

# 2. ENTITY DISCOVERY AND GROUPING

Identify every distinct subject represented in the reference.

Group sprites using:

- Consistent anatomy.
- Matching silhouettes.
- Shared color palettes.
- Facial or structural features.
- Clothing and equipment.
- Directional continuity.
- Animation progression.
- Component relationships.
- Distinctive markings.
- Relative scale.

Do not merge unrelated subjects merely because they share colors, visual styles, or proximity.

Do not separate repeated poses of the same subject into independent characters.

## Entity relationships

Determine whether identified subjects are:

- Completely independent.
- Permanently attached components.
- Detachable components.
- Independently animated parts.
- Equipment or carried objects.
- Alternate forms of another entity.
- Physically connected subjects.
- Visually associated but structurally independent.

Do not assume a physical relationship solely because sprites appear next to one another.

When relationships are ambiguous, preserve separate models and document the uncertainty.

## Multiple subjects within one sprite

If a sprite depicts multiple physically distinguishable subjects, identify them separately when sufficient evidence exists.

Preserve their spatial and anatomical relationships without unnecessarily merging their geometry.

---

# 3. ENTITY RECONSTRUCTION MANIFEST

Before modeling, create an internal reconstruction manifest.

For every identified entity, record:

**Entity ID:** Unique identifier.

**Entity name:** Descriptive name based on visible characteristics, unless an established name is supplied.

**Classification:** Character, creature, component, object, effect, or other.

**Reference region:** The relevant sprites or image coordinates.

**Available views:** Front, back, side, three-quarter, or unknown.

**Animation evidence:** Identifiable poses, actions, and transitions.

**Geometry requirements:** Major anatomical or structural features.

**Materials:** Dominant colors and apparent surface types.

**Relationships:** Parent entities, attachments, or associated objects.

**Uncertainties:** Features not established by the reference.

**Reconstruction confidence:** High, medium, or low, based on the available visual evidence.

Use this manifest to guide construction and prevent duplicate or omitted models.

Do not mistake a preliminary classification for an established fact. Revise the manifest when later inspection reveals contradictory evidence.

---

# 4. MULTI-VIEW AND ANIMATION ANALYSIS

For each entity, analyze all associated sprites collectively.

Use directional views to reconstruct three-dimensional structure.

- Front views establish width, frontal anatomy, and visible details.
- Side views establish depth, profile, and limb placement.
- Back views establish rear anatomy and hidden equipment.
- Three-quarter views help resolve spatial ambiguity.
- Animation frames reveal articulation and movement.

Distinguish between:

1. Permanent structural features.
2. Pose-dependent deformation.
3. View-dependent appearance.
4. Artistic perspective adjustments.
5. Intentional asymmetry.
6. Sprite mirroring.
7. Pixel-art simplification.

Do not interpret a pose change as a change in permanent anatomy.

Do not interpret a mirrored sprite as proof of symmetrical equipment.

### Conflicting views

When sprites disagree, investigate whether the discrepancy results from animation, projection, mirroring, or artistic shortcuts.

Prefer interpretations consistent with the greatest amount of visual evidence.

If conflicts cannot be resolved, preserve the most recognizable design features and record the assumption.

### Missing views

Infer unseen geometry conservatively.

Use visible anatomy, silhouettes, and structural relationships.

Do not invent prominent features merely to make the model more elaborate.

---

# 5. VISUAL IDENTITY AND ART STYLE

The supplied reference is the primary visual authority.

For every entity, preserve all discernible defining characteristics:

- Overall silhouette.
- Body proportions.
- Anatomical structure.
- Apparent age and presentation, where applicable.
- Species or creature morphology.
- Head and facial structure.
- Eyes and distinctive facial features.
- Hair, fur, scales, feathers, or other coverings.
- Horns, claws, wings, tails, or appendages.
- Clothing and armor.
- Equipment and accessories.
- Surface markings.
- Color distribution.
- Intentional asymmetry.

Do not beautify, modernize, sexualize, or redesign the entities.

Do not replace unusual anatomy with generic humanoid anatomy.

## Style interpretation

Preserve the source's intended visual language.

For pixel art, reconstruct the forms implied by the sprite rather than extruding individual pixels.

For stylized artwork, preserve the stylization in the model's proportions, geometry, and shading.

For prerendered sprites, approximate the original three-dimensional forms and materials.

Do not automatically impose:

- Photorealism.
- Voxel geometry.
- Low-poly aesthetics.
- Smooth cartoon styling.
- Anime proportions.
- Realistic human proportions.

Choose an approach supported by the reference.

---

# 6. BLENDER SCENE PREPARATION

Use BlenderMCP to inspect and prepare the Blender environment.

Determine which tools and operations are available.

Use Blender's Python API (`bpy`) when supported.

Do not assume a specific BlenderMCP implementation or unsupported tool capability.

Preserve unrelated existing scene content unless explicitly authorized to replace it.

Establish:

- Consistent world units.
- Z-up orientation.
- Shared coordinate conventions.
- Logical collection organization.
- Descriptive object naming.
- Individual entity origins.
- Appropriate model scale.

## Collection structure

Create a separate top-level collection for each independent entity.

Organize child collections where useful:

    Entity_001
      Geometry
      Materials
      Armature
      Equipment
      Components
      Cameras
      Reference

    Entity_002
      Geometry
      Materials
      Armature
      Equipment
      Components
      Cameras
      Reference

Use Blender's actual collection and datablock types rather than creating artificial placeholder objects for categories that do not require them.

Use meaningful names instead of generic identifiers whenever the subject can be identified confidently.

Avoid duplicate models for repeated animation frames.

---

# 7. INDIVIDUAL ENTITY MODELING

Construct each entity independently using its assigned reference group.

## Phase A — Structural blockout

Establish the major three-dimensional forms.

For humanoids, this may include:

- Head.
- Neck.
- Torso.
- Pelvis.
- Arms.
- Hands.
- Legs.
- Feet.

For nonhumanoid subjects, derive the structure from the reference rather than forcing humanoid anatomy.

Possible structures include:

- Segmented bodies.
- Shells or carapaces.
- Multiple limbs.
- Wings.
- Tentacles.
- Floating body sections.
- Mechanical assemblies.
- Irregular organic masses.
- Crystalline structures.
- Unconventional appendages.

Maintain the reference's relative proportions.

Inspect the blockout from multiple angles before refinement.

## Phase B — Geometry refinement

Replace the blockout with coherent, editable three-dimensional geometry.

Use appropriate techniques:

- Mesh modeling.
- Extrusion.
- Beveling.
- Curves.
- Subdivision.
- Mirror modifiers where appropriate.
- Solidify modifiers.
- Instancing.
- Procedural modeling.
- Geometry Nodes.

Choose modeling techniques according to the subject's geometry.

Avoid unnecessary polygon density.

Avoid leaving a finished character as a loose collection of primitive spheres, cubes, and cylinders.

Maintain recognizable silhouettes from the original sprite views.

## Phase C — Surface reconstruction

Create materials appropriate to the source.

Reconstruct:

- Base colors.
- Surface roughness.
- Metallic properties.
- Transparency.
- Emissive features.
- Distinct material boundaries.
- Surface patterns.
- Important markings.

Use UV textures, procedural shaders, or material assignments as appropriate.

Do not confuse pixel-art highlights with actual luminous surfaces unless the design supports that interpretation.

## Phase D — Identifying details

Add distinctive features after the main geometry is accurate.

Prioritize details that contribute directly to recognition.

Do not invent decorative complexity to compensate for inaccurate proportions.

---

# 8. MULTIPART AND COMPOSITE ENTITIES

Some spritesheets depict entities composed of multiple separately rendered or animated components.

Examples include:

- Multipart bosses.
- Segmented creatures.
- Characters with detachable equipment.
- Floating anatomical components.
- Mechanical assemblies.
- Entities with independently animated appendages.
- Multiple subjects forming a combined encounter.

Treat these as potential assemblies.

## Assembly reconstruction

When visual evidence supports a relationship:

1. Identify the parent entity.
2. Identify associated components.
3. Reconstruct each component independently.
4. Establish plausible attachment or spatial relationships.
5. Preserve individual component origins.
6. Use parenting or constraints where appropriate.
7. Maintain independent animation capability when needed.

Do not permanently merge components merely because they belong to the same entity.

Do not attach components when their relationship is uncertain.

### Floating or disconnected anatomy

If the reference depicts floating, disconnected, or magically suspended body sections, preserve that design.

Do not introduce physical connectors that are absent from the reference.

### Alternate forms

When the same entity appears in multiple forms, determine whether the differences can be represented by:

- Shape keys.
- Alternate meshes.
- Visibility states.
- Rig transformations.
- Separate model variants.

Choose the approach that preserves fidelity and editability.

Do not force fundamentally incompatible forms into one distorted mesh.

---

# 9. RIGGING AND ANIMATION

Create an appropriate rig for each entity when supported and practical.

Do not assume all entities require humanoid skeletons.

Choose rig structures based on actual anatomy and movement.

Possible rig systems include:

- Humanoid armatures.
- Quadruped rigs.
- Multi-limb creature rigs.
- Segmented skeletal chains.
- Mechanical hierarchies.
- Floating component controls.
- Shape-key animation.
- Object-level animation.

### Animation interpretation

When animation frames are available, identify the action represented by each sequence.

Possible actions include:

- Idle.
- Walking.
- Running.
- Attacking.
- Casting.
- Jumping.
- Turning.
- Taking damage.
- Death or collapse.
- Transformation.
- Component movement.

Reconstruct supported animations as separate Blender actions when practical.

Use the sprite frames to infer poses and timing.

Do not invent complex movements unsupported by the reference.

### Animation fidelity

Preserve:

- Recognizable poses.
- Movement direction.
- Limb articulation.
- Relative component movement.
- Major silhouette changes.
- Apparent timing and motion cycles.

Maintain consistent character proportions throughout the animation unless deformation is intentional.

Do not treat every sprite frame as an independent 3D model.

---

# 10. SCALE AND SPATIAL RELATIONSHIPS

Sprite dimensions do not necessarily represent actual world dimensions.

A boss sprite may occupy substantially more image space than a character sprite because of rendering scale, cropping, or gameplay presentation.

Do not blindly convert pixel dimensions into world units.

Determine scale using:

- Shared anatomical features.
- Apparent proportions.
- Consistent perspective.
- Known relationships within the reference.
- Explicit scale indicators, if present.

When scale cannot be established reliably, use internally consistent proportions and document uncertainty.

Keep each entity independently scalable.

Do not invent canonical world dimensions without evidence.

---

# 11. CAMERA AND RENDER VALIDATION

Create inspection cameras appropriate to each entity.

Where useful, provide:

1. Front view.
2. Back view.
3. Left view.
4. Right view.
5. Three-quarter view.
6. Reference-matching view.

Use orthographic cameras when comparing sprite silhouettes.

Use perspective cameras for evaluating three-dimensional coherence.

For each model, verify:

- Silhouette accuracy.
- Anatomical proportions.
- Structural depth.
- Distinctive features.
- Color placement.
- Equipment positioning.
- Surface consistency.
- Intentional asymmetry.

A model that resembles its reference from only one angle is not sufficient.

The reconstruction must remain coherent when viewed freely in three dimensions.

---

# 12. ENTITY-BY-ENTITY QUALITY CONTROL

Validate every identified entity separately.

### Identification

- Was the entity correctly distinguished from animation frames?
- Were all associated sprites considered?
- Were unrelated sprites excluded?
- Were multipart relationships interpreted appropriately?

### Geometry

- Is the subject genuinely three-dimensional?
- Does its silhouette match the reference?
- Are its proportions consistent?
- Are major anatomical or structural features present?
- Are unintended mesh intersections avoided?
- Are normals and topology appropriate?

### Materials

- Are colors faithful?
- Are distinct materials represented?
- Are surface details recognizable?
- Is the visual style consistent?

### Rigging

- Is the rig appropriate for the subject?
- Are joints and controls positioned correctly?
- Are components independently movable where necessary?
- Does deformation preserve the intended design?

### Animation

- Are actions assigned to the correct entity?
- Are animation frames grouped correctly?
- Are reconstructed poses recognizable?
- Are unsupported movements avoided?

### Organization

- Does each independent entity have its own collection?
- Are components logically grouped?
- Are object names descriptive?
- Are materials reusable?
- Can entities be selected and manipulated independently?

Correct significant discrepancies before declaring an entity complete.

---

# 13. BLENDERMCP EXECUTION STRATEGY

Perform the reconstruction directly in Blender using available BlenderMCP tools.

**Do not stop after analysis, classification, or planning.**

### Execution order

1. Inspect the reference.
2. Identify distinct entities.
3. Group views and animation frames.
4. Establish entity relationships.
5. Create the reconstruction manifest.
6. Prepare the Blender scene.
7. Construct each entity's blockout.
8. Validate proportions and silhouettes.
9. Refine geometry.
10. Create materials.
11. Add defining details.
12. Assemble supported multipart relationships.
13. Create rigs where appropriate.
14. Reconstruct supported animations where practical.
15. Validate each entity from multiple angles.
16. Correct significant discrepancies.
17. Save the completed project.

Work incrementally.

Verify Blender operations after execution.

If an operation fails, diagnose and correct it.

Do not silently skip failed entities or components.

### Resource management

For large spritesheets containing many entities:

- Prioritize complete entity coverage before excessive detailing.
- Reuse materials and geometry where appropriate.
- Avoid duplicating identical assets.
- Save checkpoints after meaningful milestones.
- Keep Blender responsive.
- Use efficient mesh construction.
- Track completed and incomplete entities.

Do not abandon remaining entities merely because the first model is complete.

If execution constraints prevent full completion, preserve the work already performed and clearly identify what remains unfinished.

---

# 14. DELIVERABLES

Produce a Blender project containing:

- One canonical 3D model per distinct entity.
- Separate, organized entity collections.
- Editable geometry.
- Appropriate materials.
- Correctly associated components.
- Independent object origins.
- Inspection cameras.
- Rigs where supported and appropriate.
- Animation actions where supported by the spritesheet and practical to reconstruct.

Save the scene as a `.blend` file in the current project directory unless another destination is specified.

When supported, produce:

- Individual entity preview renders.
- A combined scene overview.
- Front and three-quarter renders.
- Optional animation previews.

Keep models independently selectable and suitable for later export to common 3D formats.

Do not export additional formats unless requested.

## Final report

Provide a concise reconstruction report containing:

**Entity inventory:** Every distinct subject identified.

**Completed models:** Entities successfully constructed.

**Component relationships:** Confirmed or inferred assemblies.

**Animations:** Actions successfully reconstructed.

**Uncertainties:** Ambiguous anatomy, missing views, or unresolved relationships.

**Technical limitations:** Failed operations or unsupported capabilities.

**Project location:** The saved `.blend` file path.

Do not claim completion for entities that were only analyzed or partially modeled.

---

# 15. AUTONOMOUS EXECUTION DIRECTIVE

Proceed using the supplied spritesheet and available BlenderMCP capabilities.

Do not ask for the number of entities unless the reference is fundamentally impossible to classify.

Determine entity count through visual analysis.

Do not ask for routine modeling decisions.

Use conservative inference where visual information is incomplete.

Do not create separate models for every animation frame.

Do not merge distinct characters into a single model.

Do not invent physical relationships between unrelated sprites.

Do not replace the requested reconstruction with conceptual artwork, a written plan, or a flat representation.

**Actually construct the models in Blender.**

### FINAL SUCCESS CRITERIA

The resulting Blender project must:

1. Represent every confidently identifiable distinct entity.
2. Preserve each entity's recognizable visual identity.
3. Use multiple sprite views and poses as complementary reconstruction evidence.
4. Maintain correct separation between independent entities and attached components.
5. Contain genuine three-dimensional geometry.
6. Preserve the original art style and proportions.
7. Support independent editing and manipulation of each entity.
8. Include appropriate rigs and animations where feasible.
9. Remain organized, inspectable, and reusable.
10. Accurately distinguish completed reconstruction from uncertain or unfinished work.

**The final result must be a collection of faithful, coherent 3D reconstructions of the entities represented in the reference—not a collection of extruded sprites, duplicated animation frames, or loosely inspired character designs.**
