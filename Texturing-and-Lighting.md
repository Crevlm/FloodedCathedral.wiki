# Lighting and Textures

## Overview

This pass focused on transforming the level from a greybox into a readable and atmospheric space that supports both navigation and combat. The goal was to reinforce the **Flooded Cathedral** theme while guiding the player using lighting and material contrast instead of explicit direction.

Lighting and texturing were intentionally done after gameplay iteration to avoid rework while layouts were still changing.

---

## Example 1 – Spawn / Entrance Area

### Before (Greybox)

<img width="100%" alt="Spawn area before lighting and textures" src="https://github.com/user-attachments/assets/f56faec8-37b1-4855-b09d-3d71658521d7" />

### After (Lit + Textured)

<img width="100%" alt="Spawn area after lighting and textures" src="https://github.com/user-attachments/assets/3861a98b-6d8e-411a-9b24-4d3e950437cf" />

### Changes

- Replaced flat dev textures with **stone flooring and wall materials**
- Added **torch-based lighting** along the path
- Introduced **strong light falloff** to darken surrounding areas
- Added **architectural detail** through walls, depth, and framing

### Why

The original space lacked direction and atmosphere. The updated version:

- Establishes tone immediately
- Uses the enemy pathing and asymmetry in the wall pattern to **pull the player forward**
- Creates contrast between safe space and unknown areas

---

## Example 2 – Nave / Primary Combat Space

### Before (Greybox 1)

<img width="100%" alt="Nave greybox view 1" src="https://github.com/user-attachments/assets/70a6237e-5980-4cdc-bdd2-2e3e456a8025" />

### Before (Greybox 2)

<img width="100%" alt="Nave greybox view 2" src="https://github.com/user-attachments/assets/1b64590b-7acb-43fb-926b-fe1b5e7c8468" />

### Before (Greybox 3)

<img width="100%" alt="Nave greybox view 3" src="https://github.com/user-attachments/assets/2fc0d698-952c-4355-9d8e-0702ba998220" />

---

### After (Lit + Textured 1)

<img width="100%" alt="Nave lit and textured view 1" src="https://github.com/user-attachments/assets/96e8b09c-9eec-4e88-bbaf-fdc261a2698b" />

### After (Lit + Textured 2)

<img width="100%" alt="Nave lit and textured view 2" src="https://github.com/user-attachments/assets/babab220-6f4e-486b-98ad-c94531e5fc27" />

### After (Lit + Textured 3)

<img width="100%" alt="Nave lit and textured view 3" src="https://github.com/user-attachments/assets/e9d6d3e1-0dad-4c24-91d5-e6c0752054f1" />

---

### Changes

- Introduced **consistent stone material language** across floors and walls
- Added **center aisle texture** to guide player movement forward
- Placed **torches along the aisle** to create a visual path
- Darkened side areas to create **shadow contrast**
- Added **stained glass accents** and vertical detail to reinforce the cathedral theme
- Refined ceiling and overhead structure to create depth

### Gameplay Impact

Playtesting showed this area initially felt:

- Flat
- Directionless
- Too open with no visual hierarchy

Lighting and texturing now:

- Create a **clear focal point** at the altar area
- Guide the player forward through **light and contrast**
- Encourage movement through the center instead of hugging walls
- Add tension through darker side spaces where enemies can emerge

---

## Techniques Used

### Contrast Lighting

Bright central paths were contrasted against darker edge spaces to guide player movement and create tension.

### Layered Light Sources

Instead of relying on one strong light, I used multiple localized lights to create more natural falloff and stronger atmosphere.

### Flicker Lighting

Flickering light was used selectively to create instability and reinforce the abandoned, dangerous mood of the cathedral.

### Material Contrast

Floor, wall, trim, stained glass, and aisle textures were separated visually so that the space became easier to read during combat.

---

## What Worked

- Lighting guides the player without UI or markers
- The central aisle creates stronger directional flow
- Torch placement supports both theme and navigation
- Darkened edges increase tension during combat
- Stained glass and stone textures make the space read more clearly as a cathedral

---

## What Didn’t Work

- Early lighting was too bright and removed atmosphere
- Repetitive textures reduced visual interest before variation was added
- Some side areas may now be too dark and need slight readability adjustments

---

## Next Steps

- Add more **texture variation** in key landmark areas
- Fine-tune **light intensity balance** to avoid overly dark dead zones
- Introduce **accent lighting** for interactables and key gameplay elements