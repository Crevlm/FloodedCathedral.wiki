# Gameplay and Iteration

## Overview

This iteration focused on implementing functional gameplay systems into the greybox while addressing key issues identified during the first playtest. The primary goals were to improve early game balance, clarify progression, refine encounter design, and complete the level flow with a final objective.

This phase emphasizes **interactive elements**, including enemies, triggers, doors, keys, and progression systems, rather than visual polish.

---

## Video Walkthrough

[![Watch the Gameplay Walkthrough](https://img.youtube.com/vi/MbORbNk62Jk/0.jpg)](https://youtu.be/MbORbNk62Jk)

*This walkthrough highlights all gameplay additions and revisions, with a focus on iteration based on playtest feedback and design decisions informed by difficulty and progression principles.*

---

## Iteration Highlights

### Addressing Early Difficulty

One of the biggest issues from Playtest 1 was an immediate difficulty spike caused by a strong enemy at the start of the level. This was resolved by replacing it with a weaker enemy to create a smoother onboarding experience.

This aligns with difficulty design principles by:
- Allowing the player to learn combat basics first
- Preventing early frustration
- Establishing a more controlled difficulty curve

---

### Improving Progression Clarity (Door Problem)

The original map had unclear cause-and-effect relationships between buttons and doors.

Changes:
- Added a message to the button indicating it opens the left door  
- Ensured the silver key door now leads to a valid, completed area  

<img width="2880" height="1800" alt="Cathedral-v2_2026-04-27_20-02-00" src="https://github.com/user-attachments/assets/121db854-e2fa-45f7-bfb0-df392b8fea0d" />


This directly addresses the “Door Problem” by:
- Improving communication between player actions and world response  
- Reinforcing spatial understanding and player memory  

---

### Preventing Sequence Breaks

Players were able to bypass intended interactions.

Fixes:
- Extended the key cage so the key cannot be grabbed through bars  
- Added railings to prevent unintended falls and skips  

These changes ensure:
- Players engage with encounters as intended  
- Progression remains controlled and readable  

---

### Expanding Gameplay Systems

The level was extended to include full gameplay flow:

- Added a staircase leading to a mini-boss area  
- Introduced a jump-based traversal challenge leading to the gold crypt key  
- Built a full crypt section with new encounters  

This transforms the map from a partial layout into a **complete gameplay experience with layered progression**.

---

### Encounter Design and Balance

Combat encounters were expanded and adjusted:

- Reworked enemy placement near the key room  
- Added a zombie encounter in the crypt  
- Provided a rocket launcher to support that encounter  
- Introduced a more difficult enemy as a final boss  

This reflects lessons from difficulty balancing:
- Match enemy difficulty with available resources  
- Support the player with appropriate tools  
- Gradually increase challenge over time  

---

### Resource Distribution

Adjustments were made to improve pacing and survivability:

- Added more weapons, shells, and health throughout the map  
- Placed armor, health, and rocket ammo in the crypt  

These changes aim to:
- Support longer gameplay sequences  
- Prevent resource starvation  
- Reinforce encounter structure  

---

### End Condition and Flow

A proper level endpoint was implemented:

- Added a teleporter at the end of the map  
- Teleporter is locked until the boss is defeated  

This ensures:
- Players must complete the final encounter  
- The level has a clear and controlled ending  

---

## Challenges & Solutions

### Challenge: Incomplete Level Flow

During Playtest 1, the map was not fully connected, and progression stopped prematurely.

**Solution:**
- Completed the silver key path  
- Added new areas (mini-boss room and crypt)  
- Implemented a final objective (boss + teleporter)

---

### Challenge: Player Confusion and Weak Feedback

Players were unsure what their actions affected.

**Solution:**
- Added messaging to interactive elements  
- Improved cause-and-effect clarity between buttons and doors  

---

### Challenge: Encounter Imbalance

Encounters were either too difficult or easily bypassed.

**Solution:**
- Adjusted enemy types and placement  
- Added supporting resources  
- Restricted unintended player movement  

---

## Screenshots

### Silver Key Room Adjustments
<img width="2880" height="1800" alt="Cathedral-v2_2026-04-27_20-02-43" src="https://github.com/user-attachments/assets/50410e64-26fc-4c64-92da-2fe50704aac6" />


*The key cage was extended to prevent players from grabbing the key prematurely. Enemy placement and surrounding geometry were also adjusted to improve encounter flow.*

---

### Crypt Encounter
<img width="2880" height="1800" alt="Cathedral-v2_2026-04-27_20-03-04" src="https://github.com/user-attachments/assets/7d26e976-c2c6-47c7-8c24-7dfda9571863" />

*The crypt introduces a new combat space with a zombie encounter and a rocket launcher. This area escalates difficulty and leads into the final boss fight.*

---

## Reflection

This iteration focused on translating feedback into concrete gameplay improvements. The map now supports a full gameplay loop with clearer progression, more intentional encounters, and a defined end condition.

The most important takeaway from this phase was the importance of **clear player communication and controlled difficulty scaling**. Small changes to geometry, messaging, and resource placement had a significant impact on how players experienced the level.

Future iterations will focus on refining combat spaces, improving verticality, and further balancing resource distribution.