# YouTube Banner AI Skills: Safe-Zone Prompt Kit

> **Free Creator Tools:** [Tooltri](https://tooltri.com) · [Spin Names Now](https://spinnamesnow.com) · [Fontaly](https://fontaly.com) · [Emojella](https://emojella.com)

Open-source prompt templates and drop-in AI agent skills for generating YouTube channel banners that fit inside the **All Devices safe zone** (`1546 × 423 px`, centered inside a `2560 × 1440 px` canvas). Your branding stays intact on phones, tablets, and desktops.

---

## Featured Showcase: WHATEVER MINUTES

<p align="center">
  <img src="examples/content-whatever-minutes.png" alt="Whatever Minutes: Shorts, Ideas, Fun" width="100%" />
</p>

<p align="center">
  <strong>WHATEVER MINUTES</strong> (<code>SHORTS. IDEAS. FUN.</code>) — Generated with the Master Safe-Zone Template so the stopwatch emblem, comic lettering, subscribe badge, and tagline stay centered and uncropped on every screen.
</p>

---

## Live Test Results

I generated these banners using the templates in this repo. Every logo, title, handle, and tagline sits cleanly inside the central `1546 × 423 px` safe strip. The outer edges only hold decorative background textures.

| Indie Maker | Software Developer |
| :---: | :---: |
| ![Indie Maker: Shipping Solo](examples/indie-maker-shipping-solo.png) | ![Software Developer: Devstack](examples/software-developer-devstack.png) |
| **SHIPPING SOLO** (`@IndieMaker`) | **DEVSTACK** (`CODE. DEBUG. DEPLOY.`) |

| Content Creator | Gamer |
| :---: | :---: |
| ![Content Creator: Frame & Story](examples/content-creator-frame-story.png) | ![Gamer: Apex Pixel](examples/gamer-apex-pixel.png) |
| **FRAME & STORY** (`@FrameAndStory`) | **APEX PIXEL** (`STREAMS. CLIPS. GG.`) |

| Master Template Showcase |
| :---: |
| ![Nexus Creative: Tech, Design, Future](examples/nexus-creative-banner.png) |
| **NEXUS CREATIVE** (`TECH • DESIGN • FUTURE`) |

**Want the exact prompts behind each banner?** Check out [`EXAMPLES.md`](EXAMPLES.md).

---

## YouTube Banner Size and Safe Zones

YouTube shows one image file across very different screen sizes. Treat the outer edges as decorative background only:

| Device / View | Dimensions | Placement Notes |
| :--- | :--- | :--- |
| **Upload / TV** | `2560 × 1440 px` | Full 16:9 canvas (minimum: `2048 × 1152 px`, max `6 MB`) |
| **Desktop** | `2560 × 423 px` | Full-width center horizontal strip |
| **Tablet** | `1855 × 423 px` | Centered horizontal strip |
| **Mobile / All Devices Safe Zone** | **`1546 × 423 px`** | **Dead-center strip (`1235 × 338 px` at minimum upload)** |

> **Why pixel prompts fail:** Most image generators don't follow exact pixel coordinates well. Instead, use **relative percentages**. Keep all text, logos, and icons within the **middle 60% width × middle 30% height**, and pad the outer edges with background texture.

---

## Included Files

- `README.md`: Safe-zone reference, showcase gallery, and master prompt templates.
- `EXAMPLES.md`: Copy-paste prompts for Indie Maker, Software Developer, Content Creator, and Gamer channels.
- `examples/`: Folder for the generated test result images shown above.
- `SKILL.md`: Standard Agent Skill format for **Antigravity** and **Claude Skills** (also saved in `.agents/skills/youtube-banner/SKILL.md`).
- `CLAUDE.md`: Drop-in instructions for **Claude Code** and **Claude Projects**.
- `AGENTS.md`: Drop-in instructions for **OpenAI Codex** and multi-agent repos.
- `LICENSE`: MIT License.

---

## Prompt Templates

### 1. Master "From Scratch" Banner Template (Text-to-Image)

```text
A professional YouTube channel banner in a 16:9 widescreen aspect ratio (2560x1440 layout).

COMPOSITION & SAFE ZONE:
Strictly keep all text, logos, icons, and core branding scaled down and tightly grouped inside the dead-center horizontal strip, occupying no more than the middle 60% of the width and the middle 30% of the height (the central 1546x423 safe area). Surround this central lockup with generous empty breathing room. The outer top, bottom, far-left, and far-right edges must contain ONLY continuous decorative background textures. No text, no faces, no logos, and no critical elements near the edges.

CENTRAL LOCKUP (inside the safe zone):
- Center: [Your Channel Name] in [font style, e.g., bold 3D comic lettering / sleek metallic sans-serif / glowing serif], accompanied by [main icon/mascot/emblem].
- Left of center: [optional small element, e.g., a compact red YouTube play button with crisp white "SUBSCRIBE" text / @YourHandle].
- Right of center: [optional tagline separated by a thin vertical divider, e.g., "SHORTS. IDEAS. FUN." / "NEW VIDEOS EVERY FRIDAY"].

BACKGROUND & LIGHTING (outer edges):
[Describe continuous background, e.g., dark matte black background with diagonal charcoal streaks, subtle halftone dots, and vibrant teal/neon green angular shards framing the far corners].

STYLE & QUALITY:
[Art style, e.g., sharp vector graphic design / hyper-realistic 3D CGI, volumetric lighting, crisp edges]. High contrast for instant readability at small mobile sizes. No clutter, no border frames, no watermarks.
```

### 2. "Shrink & Reframe" Redesign Template (Image-to-Image)

```text
Edit this YouTube channel banner image to fit the YouTube "All Devices" safe zone (1546x423 centered inside a 2560x1440 16:9 canvas).

ACTION:
Keep the exact same design, fonts, colors, logo, and style from the reference image. Scale down the entire central lockup (the channel name, main icon, left subscribe badge, vertical divider, and right tagline) to roughly 60% of its current size and center it in the middle of the frame.

BACKGROUND EXTENSION:
Smoothly extend the dark background, diagonal lines, halftone dots, and corner graphic accents outward to fill the wide margins on the top, bottom, far left, and far right.

CONSTRAINT:
Make sure the outer top 35%, bottom 35%, left 20%, and right 20% contain zero text and zero important icons, only decorative background. Keep everything crisp, balanced, and uncropped.
```

### 3. Follow-Up Fix Prompt (If It's Still Too Wide)

```text
Shrink the center text and icons another 20% smaller and pad the left, right, top, and bottom with more of the plain dark background.
```

---

## License

MIT License. You're free to use, fork, and adapt this kit for any YouTube channel or AI workflow.
