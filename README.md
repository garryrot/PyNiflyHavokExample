This repo contains a template (and short tutorial) how to create Havok-Enabled Earrings for Fallout4 with PyNifly.

This does not require Havok Content tools, and works with plain PyNifly. 

This repo contains a blender file with a ready-made setup, that you can experiment on an export to Fallout.

Disclaimer: I'm not an expert on this topic, I'm just documenting some setups that worked for me, that I discovered via Trial and Error. Things might be suboptimal or even wrong, handle all information you find here with care.

# Prerequisites

- Blender 5.x with **PyNifly v30.4.0+** installed. You need this version or newer, otherwise BSClothExtraData will not work. Get it here: https://github.com/BadDogSkyrim/PyNifly/releases

# Earrings: How the Cloth Sim Works:

Fallout 4 Havok Cloth does **not** simulate your high-poly visual mesh directly:

1. A lightweight **sim mesh** (`Cloth:*`) under a `BSClothExtraData` Empty simulates a **3-vertex triangle**.
2. Two pinned vertices form the **hinge axis**; one free vertex hangs below as the **pendulum weight**.
3. Havok drives a custom **cloth bone** (`Cloth_*`) from that triangle.
4. Your visual mesh is standard-skinned 100% to `Cloth_*`.

# Content

- HavokCloth_Earrings_Template.blend - Blender project with the physics-powered Earring

- [HAVOK_CLOTH_EXPORT.md](HAVOK_CLOTH_EXPORT.md) — Describes how to export the `.nif` from `.blend` for use in-game
- [HAVOK_CLOTH_REBONE.md](HAVOK_CLOTH_REBONE.md) — How to move the sim to a different parent bone. HavokCloth_AlternativeBone_Template.blend contains the result of this process. 
- [HAVOK_CLOTH_CUSTOM_PROPERTIES.md](HAVOK_CLOTH_CUSTOM_PROPERTIES.md) — Explanations for the most common properties and how to change them
- [ExampleMod](ExampleMod) / [ExampleMod_Spriggit](ExampleMod_Spriggit) — Ready-to-install ESL-flagged example plugin and Spriggit YAML source

![Bone and sim triangle setup](images/Bone-Setup.png)

# Tips on AI Usage

With frontier models and Blender MCP, it is perfectly possible to ask AI to set up a more complex cloth sim for you. You can also ask it to do any of these steps for you.

Do not expect things to look right on the first try; expect to do several iterations of exporting the `.nif`, checking it in-game, and giving feedback to the agent, but you will get there.

I successfully used Gemini's Neon model to set up a few more complex physics setups (animated chains, padlocks), which look more or less okay.