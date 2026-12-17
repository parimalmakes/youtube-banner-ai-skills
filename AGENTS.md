# AGENTS.md: YouTube Banner Safe-Zone Agent Instructions

This repo gives you standardized prompt templates for YouTube channel banners.

## Agent Behavior
- When you're asked for a YouTube banner prompt or redesign instruction, enforce the **YouTube All Devices safe zone** (`1546 × 423 px`, centered within `2560 × 1440 px`).
- Turn pixel specs into **relative percentage constraints** in every image prompt:
  - Core branding, text, and icons: **central 60% width × 30% height**.
  - Outer margins (top 35%, bottom 35%, left 20%, right 20%): **decorative background only**.
- Output ready-to-copy prompts without filler.
- For existing images that get cropped on mobile or desktop, give both a **Shrink & Reframe** prompt and a **20% smaller follow-up** prompt.
