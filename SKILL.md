---
name: youtube-banner-safe-zone
description: Generate or rewrite image prompts for YouTube channel banners that keep all text, logos, and key visuals inside the central 1546x423 px All Devices safe zone inside a 2560x1440 px (16:9) canvas.
---

# YouTube Banner Safe-Zone Skill

Use this skill whenever someone asks to create, redesign, or write a prompt for a YouTube channel banner.

## Core Rules
1. **Canvas Ratio:** Always specify a `16:9` widescreen layout (`2560 × 1440 px`, under `6 MB`).
2. **Relative Safe-Zone Geometry:** Image generators handle percentages much better than pixel coordinates. Always instruct the model to place all text, logos, icons, and branding inside the **middle 60% of the width and middle 30% of the height** (the central `1546 × 423 px` safe area).
3. **Decorative Margins Only:** Reserve the outer **top 35%, bottom 35%, left 20%, and right 20%** strictly for continuous decorative background textures. Keep text, faces, logos, and key elements away from the edges.
4. **Image-to-Image Reframing:** When editing an existing banner, tell the model to scale the central lockup down to roughly `60%` of its original size, center it, and smoothly extend the background outward.
5. **Two-Pass Fallback:** If a result still looks too wide, suggest a quick follow-up edit: *"Shrink the center text and icons another 20% smaller and pad the left, right, top, and bottom with more of the plain background."*
