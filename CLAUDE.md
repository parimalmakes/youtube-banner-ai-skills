# CLAUDE.md: YouTube Banner Safe-Zone Rules

When you're helping someone create, edit, or write prompts for YouTube channel banners in this project, follow these rules:

- **Target Dimensions:** `2560 × 1440 px` (16:9 aspect ratio, max 6 MB).
- **Safe Zone:** Keep all text, logos, faces, and key icons grouped in the **middle 60% width × middle 30% height** (the central `1546 × 423 px` All Devices safe area).
- **Outer Bleed:** The outer top 35%, bottom 35%, left 20%, and right 20% should hold only continuous decorative background textures, with zero text or important elements.
- **Prompt Structure:** Always organize prompts into these four sections:
  1. `COMPOSITION & SAFE ZONE`
  2. `CENTRAL LOCKUP` (center title, optional left CTA/handle, optional right tagline)
  3. `BACKGROUND & LIGHTING`
  4. `STYLE & QUALITY`
- **Redesigns:** For existing banners, tell the model to scale the central lockup down to about `60%`, center it, and smoothly extend the background outward.
