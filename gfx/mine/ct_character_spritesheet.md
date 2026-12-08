# CHRONO TRIGGER–STYLE CHARACTER SPRITESHEET

## INPUT

**CHARACTER NAME:** [OPTIONAL]

Designate the supplied character reference as **@Image1**.

**@Image1 is the only image input and the absolute authority for the character's identity and personal design.**

Create a complete, professionally crafted **16-bit JRPG character spritesheet** of the character in @Image1, faithfully translating them into the visual language of Chrono Trigger on the Super Nintendo / Super Famicom.

The final result must resemble a sophisticated character sprite asset created by an experienced Squaresoft pixel artist during the mid-1990s.

Prioritize the artistic quality of major playable character sprites rather than simplified background NPC sprites.

Do not reproduce the composition, interface, character roster, or layout of any external reference screenshot.

---

# PRIMARY DIRECTIVE

Translate the character from @Image1 into a visually sophisticated Chrono Trigger-style character spritesheet.

**Character fidelity, sprite definition, expressive animation, and artistic quality take absolute priority over frame quantity.**

Every individual sprite must be sufficiently detailed to function as a standalone character asset.

Preserve the character's recognizable:

- Facial characteristics
- Hairstyle and hair volume
- Hair color
- Skin tone
- Apparent age
- Body type and silhouette
- Anatomical characteristics
- Clothing construction
- Armor
- Jewelry
- Accessories
- Headwear
- Distinctive markings
- Important props
- Overall color identity

Translate these characteristics through deliberate pixel-art techniques rather than eliminating them for convenience.

The result should look as though the character had originally been designed for Chrono Trigger by its professional sprite artists.

---

# 1. SPRITE STYLE LOCK

Match the sophisticated visual language of Chrono Trigger's major playable characters and important story NPCs.

Required characteristics:

- Authentic 16-bit SNES pixel art
- Carefully constructed character anatomy
- Expressive, readable facial features
- Clearly defined torso, arms, legs, and footwear
- Strong and distinctive character silhouettes
- Deliberate, hand-placed pixel clusters
- Selective exterior and interior outlines
- Carefully controlled shading
- Rich but restrained color separation
- Distinct material rendering
- Expressive posture and body language
- Sophisticated hair and clothing animation
- Strong visual definition at native sprite resolution
- Characteristic mid-1990s Squaresoft craftsmanship

Use stylized JRPG proportions without excessively compressing the character.

The character should possess a recognizable body beneath their clothing, rather than appearing as an oversized head attached to a miniature body.

**Do not confuse retro pixel art with crude, primitive, or excessively simplified pixel art.**

The character must retain visual sophistication despite the limited resolution.

### Forbidden stylistic interpretations

- Generic chibi pixel art
- Super-deformed mascot proportions
- RPG Maker-style miniature sprites
- Oversized heads with severely compressed bodies
- Featureless clothing silhouettes
- Primitive 8-bit character designs
- Modern high-resolution anime illustrations with pixelation filters
- Mobile-game pixel art
- Generic pixel-art avatars

---

# 2. CHARACTER PROPORTIONS AND ANATOMY

Use natural, stylized 16-bit JRPG character proportions appropriate to Chrono Trigger.

Maintain sufficient vertical space to communicate:

- Head and facial features
- Neck and shoulders
- Chest and torso
- Waist and hips
- Arms and hands
- Legs and footwear

Do not sacrifice torso definition to accommodate elaborate hairstyles or headwear.

Large hairstyles, hats, horns, ears, or accessories must extend beyond the underlying anatomical silhouette rather than forcing the entire body to become smaller.

Maintain the character's recognizable physical characteristics from @Image1.

Do not arbitrarily:

- Widen the waist
- Reduce or enlarge the bust
- Change the body type
- Shorten the torso excessively
- Change apparent age
- Alter species-specific anatomy
- Remove distinctive physical characteristics

Translate anatomy into the sprite medium without redesigning the character.

---

# 3. SCALE AND NATIVE RESOLUTION

Target approximately:

**24–32 native pixels wide × 40–48 native pixels tall for the standing character.**

These dimensions are a visual target, not a rigid restriction.

Additional pixel space may be used when necessary to preserve:

- Voluminous hairstyles
- Elaborate headwear
- Large ears
- Capes
- Flowing garments
- Weapons
- Wings
- Tails
- Distinctive character anatomy

Never compress the character merely to fit an arbitrary bounding box.

All frames must share a consistent apparent native pixel resolution.

### Canvas allocation

Use the largest practical output canvas.

Allocate sufficient space to every individual sprite before determining the final sheet layout.

Do not reduce individual sprite definition to accommodate unnecessary additional frames.

If output resolution is limited, prioritize fewer, higher-quality, meaningfully distinct sprites.

**A smaller collection of professionally crafted sprites is preferable to a densely packed collection of inferior sprites.**

If enlarged for presentation, use clean integer nearest-neighbor scaling.

Do not use smooth interpolation, artificial pixel textures, or inconsistent pixel sizes.

---

# 4. CHARACTER DESIGN TRANSLATION

Treat every major visual element in @Image1 as an intentional part of the character's design.

Preserve the construction and visual relationships between individual elements.

### Hair

Maintain:

- Original hairstyle
- Hair color
- Hair volume
- Hair length
- Parting and bangs
- Ponytail placement
- Distinctive locks and curls
- Directional consistency

Use deliberate highlight and shadow clusters to communicate hair volume.

Hair must respond naturally to movement and changes in posture.

Do not reduce elaborate hairstyles to generic rounded masses.

### Clothing and armor

Preserve recognizable garment construction.

Distinguish individual elements through color, silhouette, interior outlines, and shading.

Maintain visible separation between:

- Upper garments
- Lower garments
- Armor components
- Exposed skin
- Belts and straps
- Sleeves
- Gloves
- Capes
- Footwear
- Jewelry and ornamentation

Do not merge multiple garments into a single featureless shape.

Long dresses, robes, skirts, and capes must retain recognizable construction and fabric volume.

Do not replace long garments with shorter garments merely to simplify animation.

### Accessories

Preserve identity-defining accessories, including glasses, headpieces, gemstones, jewelry, and other distinctive elements.

Represent small accessories using carefully selected pixel clusters.

Do not omit accessories merely because they are difficult to render.

### Material definition

Communicate differences between:

- Skin
- Hair
- Cloth
- Leather
- Metal
- Gemstones
- Decorative trim

Use discrete color clusters and controlled highlights appropriate to each material.

Avoid rendering every surface with the same shading technique.

---

# 5. REQUIRED ANIMATION INVENTORY

Create approximately **56 meaningful, individually crafted animation frames**.

Use the following inventory as the default allocation.

Do not generate additional near-identical frames merely to fill available space.

## Standing / Idle — 4 frames

- Facing down
- Facing left
- Facing right
- Facing up

Each direction must be clearly distinguishable.

## Walking — 16 frames

Four frames per cardinal direction:

- Walking down
- Walking left
- Walking right
- Walking up

Each four-frame sequence must represent a coherent looping walking cycle.

Include meaningful changes in:

- Foot placement
- Leg position
- Arm movement
- Body weight distribution
- Hair displacement
- Clothing movement
- Accessory movement

Adjacent frames must represent genuinely different animation phases.

## Running — 16 frames

Four frames per cardinal direction:

- Running down
- Running left
- Running right
- Running up

Running must be visually distinct from walking.

Use:

- Longer strides
- Stronger arm movement
- Forward body inclination
- More pronounced weight displacement
- Increased hair momentum
- Increased fabric movement
- Energetic posture

Do not simply reuse walking sprites.

## Emotional reactions — 8 frames

Include distinct poses for:

1. Surprised
2. Hurt / taking damage
3. Staggering
4. Knocked down
5. Unconscious
6. Happy / celebrating
7. Angry or determined
8. Sad or distressed

Every reaction must communicate emotion through the entire body, not merely a changed mouth or floating expression symbol.

## Interaction and action — 6 frames

Include:

1. Speaking or gesturing
2. Examining an object
3. Reaching forward
4. Raising an arm
5. Using an item
6. Defensive or startled stance

These poses must be visually distinct from ordinary idle frames.

## Character-specific actions — 6 frames

Create actions appropriate to the character's established design.

Where supported by @Image1, these may include:

- Combat-ready stance
- Preparing an attack
- Executing an attack
- Magical preparation
- Magical release
- Recovery or finishing pose

If the character has no established weapon, do not invent a permanent signature weapon.

If the character has no recognizable combat or magical theme, substitute additional expressive interactions appropriate to their design.

Any temporary effects must remain visually subordinate to the character.

---

# 6. ANIMATION QUALITY LOCK

Every animation frame must be designed as part of a coherent movement sequence.

Do not treat animation as a collection of unrelated standing illustrations.

Communicate movement through:

- Anticipation
- Follow-through
- Momentum
- Weight transfer
- Changes in balance
- Secondary motion
- Clear directional intent

### Secondary animation

Hair, clothing, capes, jewelry, and accessories must respond independently to the character's primary movement.

For example:

- Long hair trails behind running movement.
- Ponytails bounce and change curvature.
- Capes lift, trail, and settle.
- Loose sleeves respond to arm movement.
- Skirts and robes shift around moving legs.
- Jewelry and hanging ornaments follow body momentum.

Do not render hair and clothing as rigid objects attached to the character.

### Long garments

Characters wearing dresses, robes, or floor-length garments must still demonstrate convincing locomotion.

Communicate hidden leg movement through:

- Alternating hem displacement
- Changes in fabric tension
- Shifting folds
- Changes in garment silhouette
- Visible footwear where physically appropriate
- Torso and shoulder movement

Do not shorten the garment or replace it with trousers.

Do not depict the character as a rigid object sliding across the ground.

---

# 7. DIRECTIONAL CONSISTENCY

The character must remain unmistakably the same individual from every direction.

## Front view

Preserve:

- Recognizable facial characteristics
- Front clothing construction
- Hair framing
- Visible accessories
- Character-specific anatomy

## Left-facing view

Create a genuine left-facing profile.

The face, torso, feet, and movement must point left.

## Right-facing view

Create a genuine right-facing profile.

The face, torso, feet, and movement must point right.

## Back view

Reconstruct the rear design logically from @Image1.

Preserve:

- Rear hairstyle
- Ponytail placement
- Cape construction
- Rear clothing
- Straps and ornaments
- Footwear
- Character silhouette

Do not substitute a three-quarter front view for a rear view.

### Asymmetry

Preserve physically consistent placement of asymmetric design elements.

Do not blindly mirror sprites when doing so would relocate:

- Hair partings
- Single-sided accessories
- Asymmetric clothing
- Weapons
- Markings
- Jewelry

**All four cardinal directions are mandatory.**

Repeated right-facing or left-facing sprites do not satisfy the directional requirements.

---

# 8. PIXEL ART CRAFTSMANSHIP

Every sprite must demonstrate deliberate pixel-art construction.

Use:

- Hard pixel edges
- Consistent apparent pixel dimensions
- Controlled diagonal stair-stepping
- Intentional pixel clusters
- Selective dark exterior outlines
- Selective interior outlines
- Carefully positioned highlights
- Distinct shadow regions
- Clear separation between adjacent forms
- Controlled color transitions

Interior outlines should help distinguish overlapping anatomy, hair, garments, armor, and accessories.

Do not rely exclusively on a dark exterior outline surrounding indistinct internal shapes.

Use enough internal detail to preserve the character's design without introducing noisy or random pixels.

### Prohibited rendering techniques

- Anti-aliasing
- Blurry interpolation
- Painterly brushwork
- Vector-smooth curves
- Soft gradients
- Photorealistic lighting
- 3D rendering
- Modern HD-2D effects
- Artificial pixelation filters
- Random dithering
- Inconsistent pixel sizes
- Excessive isolated pixels

The result must appear intentionally drawn as pixel art rather than converted from a modern illustration.

---

# 9. COLOR AND PALETTE

Use a controlled, SNES-inspired palette that faithfully represents the character.

Prioritize:

- Recognizable character colors
- Strong local contrast
- Distinct material colors
- Clear separation between overlapping forms
- Carefully selected highlight and shadow ramps
- Subtle warm and cool color relationships
- Consistency across every animation frame

Do not unnecessarily desaturate the character.

Do not reduce the palette so aggressively that clothing, skin, hair, and accessories become indistinguishable.

Light-colored characters must receive the same degree of visual definition as dark-colored characters.

White, silver, pale blue, lavender, and other light materials should retain visible construction through controlled shadow colors and selective outlines.

Avoid:

- Excessive color counts
- Modern neon bloom
- HDR lighting
- Semitransparent shading
- Unnecessary gradient ramps
- Muddy color separation
- Washed-out details

Maintain a consistent palette across the entire sheet.

---

# 10. FACIAL DESIGN AND EXPRESSION

Preserve recognizable facial identity through sophisticated low-resolution facial shorthand.

Use:

- Small but expressive eyes
- Carefully positioned eyebrows
- Minimal nose indication
- Readable mouth shapes
- Character-specific facial framing
- Recognizable eyewear where applicable

Do not render every expression using the same face.

Emotional reactions must include meaningful changes in:

- Eye shape
- Eyebrow position
- Mouth shape
- Head angle
- Shoulder position
- Arm placement
- Overall posture

Avoid generic mascot expressions that erase the character's apparent age or personality.

---

# 11. CHARACTER IDENTITY LOCK

@Image1 determines **who the character is**.

Chrono Trigger determines **how the character is rendered**.

Do not replace the character with:

- Crono
- Marle
- Lucca
- Frog
- Robo
- Ayla
- Magus
- Schala
- Another existing Chrono Trigger character
- A generic anime hero
- A generic fantasy RPG character

Do not borrow another character's costume, hairstyle, anatomy, or signature weapon.

Preserve unusual characteristics rather than normalizing them into conventional fantasy designs.

The character must remain identifiable independently of the requested artistic style.

---

# 12. SPRITESHEET LAYOUT

Present the result as one flat, professionally organized spritesheet.

Use a strict rectangular grid with a maximum of eight columns.

Maintain:

- Equal cell dimensions
- Consistent character scale
- Consistent pixel resolution
- Consistent standing baseline
- Consistent animation anchor points
- Generous separation between frames
- Sufficient clearance for extended limbs
- Sufficient clearance for hair and clothing
- Sufficient clearance for action effects

Arrange the approximately 56 frames into logical animation groups.

Keep frames belonging to the same animation sequence adjacent and in playback order.

Use empty cells where necessary rather than inserting redundant sprites.

Do not stretch, shrink, or distort individual sprites to fill their cells.

Knocked-down and unconscious poses must preserve the character's anatomical scale even when their orientation changes.

No overlapping sprites.

No cropped sprites.

No fused animation frames.

---

# 13. BACKGROUND

Use a single flat, completely uniform background color that contrasts with the character.

**Preferred background: solid neutral medium gray.**

The background must remain identical throughout the entire image.

No:

- Gradients
- Textures
- Vignettes
- Scenery
- Floor
- Ground shadows
- Decorative borders
- Visible grid lines
- UI
- Text labels
- Character names
- Frame numbers
- Game logos
- Mock game screenshots

The output is a game-development asset sheet, not a presentation poster.

---

# 14. QUALITY CONTROL

Before finalizing, verify that:

1. Every sprite depicts the same character.
2. The character remains unmistakably recognizable from @Image1.
3. Anatomical proportions remain consistent.
4. The character is not excessively compressed or super-deformed.
5. Clothing retains recognizable construction.
6. Hair retains recognizable shape and volume.
7. Accessories remain present and correctly positioned.
8. Colors remain consistent across frames.
9. All four cardinal directions are represented.
10. Walking frames form coherent animation sequences.
11. Running frames are meaningfully different from walking frames.
12. Hair and clothing demonstrate secondary motion.
13. Emotional reactions communicate distinct body language.
14. Every frame contributes meaningful animation or interaction.
15. No unnecessary duplicate frames occupy the sheet.
16. Individual sprites retain strong internal definition.
17. All sprites share the same apparent native resolution.
18. No sprite uses smooth or painterly rendering.
19. No sprite overlaps or merges with another.
20. No existing Chrono Trigger character has replaced the supplied character.
21. The background is completely uniform.
22. The sheet resembles professionally crafted game-development assets rather than a collage of miniature illustrations.

If a conflict exists between frame quantity and sprite quality, prioritize sprite quality.

---

# OUTPUT LOCK

Output exactly **ONE complete spritesheet**.

The sheet must contain **ONE character only: the character from @Image1**.

No additional characters.

No portraits.

No reference-image reproduction.

No environment.

No title.

No explanatory text.

No sprite labels.

No fake game interface.

No concept-art panels.

No decorative presentation.

The final image should immediately read as:

**“A professionally crafted, previously unused major-character spritesheet recovered from a mid-1990s Squaresoft SNES RPG, featuring sophisticated pixel-art construction, faithful character design, and expressive animation.”**