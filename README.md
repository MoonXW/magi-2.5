<div align="center">

# ImagiVideo — MAGI 2.5 AI Video Generator & Creative Playbook

**Turn text prompts, start/end keyframes, and multimodal references into 4–30s 1080p cinema videos with native synchronized audio in a single pass.**

[![Official Studio](https://img.shields.io/badge/Official%20Website-imagivideo.app-000000?style=for-the-badge&logo=googlechrome&logoColor=white)](https://imagivideo.app)
[![Resolution](https://img.shields.io/badge/Output-1080p%20Full%20HD%20@%2025fps-2563eb?style=for-the-badge)](https://imagivideo.app/#workspace)
[![Duration](https://img.shields.io/badge/Duration-4–30s%20Single%20Pass-7c3aed?style=for-the-badge)](https://imagivideo.app/#how-it-works)
[![Native Audio](https://img.shields.io/badge/Audio-Single--Stream%20Synced-059669?style=for-the-badge)](https://imagivideo.app/#controls)
[![License: MIT](https://img.shields.io/badge/License-MIT-f59e0b?style=for-the-badge)](./LICENSE)

**English** | [简体中文](./README_CN.md)

<br />

<a href="https://imagivideo.app">
  <img src="./assets/featured-montage.jpg" alt="ImagiVideo MAGI 2.5 AI Video Generator Showcase Montage" width="100%" />
</a>

*Launch the live studio directly at **[https://imagivideo.app](https://imagivideo.app)***

</div>

---

## Table of Contents

- [What is ImagiVideo?](#what-is-imagivideo)
- [Core Capabilities & Technical Specs](#core-capabilities--technical-specs)
- [Supported AI Video Models](#supported-ai-video-models)
- [Showcase & Real-World Use Cases](#showcase--real-world-use-cases)
- [Who Is ImagiVideo Built For?](#who-is-imagivideo-built-for)
- [How to Create a Video in 3 Steps](#how-to-create-a-video-in-3-steps)
- [Prompt Engineering Guide & Template Library](#prompt-engineering-guide--template-library)
- [Pricing & Credits Overview](#pricing--credits-overview)
- [Model Comparison Guides](#model-comparison-guides)
- [Frequently Asked Questions (FAQ)](#frequently-asked-questions-faq)
- [Official Links & Support](#official-links--support)

---

## What is ImagiVideo?

**[ImagiVideo](https://imagivideo.app)** is an independent web-based AI video creation studio built around **Sand.ai's MAGI 2.5** model family alongside leading cinema models (**MAGI 2.5 Flash**, **MAGI 2 (480B MoE)**, **Seedance 2.5**, and **Veo 3.1**).

Instead of generating silent clips and stitching sound effects or voiceovers in separate editors, ImagiVideo leverages **single-stream audio-video synthesis** to produce **native 1080p Full HD video** with **frame-accurate synchronized dialogue, foley, ambient room tone, and score** in one pass—complete with watermark-free MP4 exports and transparent per-second credit billing.

This repository serves as an open community guide, showcase gallery, and reusable prompt playbook for creators, filmmakers, marketers, and art directors using **[imagivideo.app](https://imagivideo.app)**.

---

## Core Capabilities & Technical Specs

| Capability | Specification on ImagiVideo |
| :--- | :--- |
| **Native Resolution & FPS** | Native **1080p Full HD** at **25 fps** across all generations |
| **Clip Duration** | **4 to 30 seconds** continuous single-pass (`4–15s` on MAGI 2.5 Flash; `5s` default draft) |
| **Aspect Ratios** | 6 formats: `16:9`, `9:16`, `1:1`, `4:3`, `3:4`, and `21:9` widescreen cinema |
| **Synchronized Native Audio** | Joint video/audio token generation (lip-synced speech via `"quotes"`, foley, ambience, score); toggleable on/off at no extra surcharge |
| **Generation Modes** | **Text to Video**, **Image to Video** (First Frame + optional End Frame), and **Omni-Reference** |
| **Multimodal Reference Control** | Combine character portraits, motion reference videos, and audio timbre clips in one generation pass |
| **Prompt Capacity** | Up to **8,000 characters** with timed beat direction (e.g., `0–3s`, `3–6s`) |
| **Batch Variations** | Generate **1 to 4** synchronized variations per run for fast A/B creative testing |
| **Edit & Extend** | Prompt-driven video editing (weather, wardrobe, backdrop swaps) and seamless scene extension up to 30s |
| **Export Format** | Instant **watermark-free MP4** download (commercial license included on paid packs & plans) |

---

## Supported AI Video Models

Switch engines inside the **[ImagiVideo Studio](https://imagivideo.app/#workspace)** depending on whether you need multimodal continuity, fast iteration, high-motion choreography, or studio photorealism:

| Model | Credit Rate | Key Strengths | Best Used For |
| :--- | :---: | :--- | :--- |
| **MAGI 2.5** *(Flagship)* | `20 cr/s` | Omni-reference continuity, 4–30s single pass, native 1080p & synced audio | Multi-shot cinema, commercial films, dialogue & foley scenes |
| **MAGI 2.5 Flash** *(Fast)* | `20 cr/s` | Rapid 4–15s generation, native 1080p & optional audio | Quick storyboard tests, social hooks, A/B ad drafts |
| **MAGI 2 (480B MoE)** *(Live)* | `20 cr/s` | Sand.ai single-stream audio-video transformer, Start/End frame locks | Controlled keyframe interpolation & narrative tests |
| **Seedance 2.5** | `28 cr/s` | High-motion choreography & dynamic multi-shot 1080p synthesis | Action sequences, dance, high-energy social ads |
| **Veo 3.1** | `32 cr/s` | Photorealistic physics & studio lighting fidelity | Luxury product macro shots, architectural & realism scenes |

---

## Showcase & Real-World Use Cases

Below are 8 production workflows demonstrating how **Text to Video**, **Image to Video**, **Omni-Reference**, and **Single-Stream Native Audio** work in practice on **[ImagiVideo](https://imagivideo.app/#showcase)**.

---

### Case 1: Sci-Fi Orbital Cinema (`21:9` Widescreen · Text to Video)

> **Official Demo Video**: [▶ Watch `scene-saturn.mp4` on ImagiVideo](https://imagivideo.app/video/magi/scene-saturn.mp4)

<a href="https://imagivideo.app/video/magi/scene-saturn.mp4">
  <img src="./assets/scene-saturn.jpg" alt="Saturn Ice Rings Orbital Flyby generated with MAGI 2.5 on ImagiVideo" width="100%" />
</a>

- **Use Case**: Film pre-visualization, sci-fi title sequences, widescreen VFX concept pitches.
- **Settings**: `MAGI 2.5` · `21:9` · `1080p` · `Native Audio ON`
- **Prompt**:
  ```text
  Ultra-wide 21:9 cinema shot gliding inches above Saturn’s shimmering ice rings. Millions of crystalline boulders catch crisp rim sunlight against pitch-black space while a deep sub-bass drone and crystalline particle chimes resonate.
  ```

---

### Case 2: Narrative Drama & Timed Camera Beats (`16:9` · Text to Video)

> **Official Demo Video**: [▶ Watch `demo-lighthouse.mp4` on ImagiVideo](https://imagivideo.app/video/magi/demo-lighthouse.mp4)

<a href="https://imagivideo.app/video/magi/demo-lighthouse.mp4">
  <img src="./assets/demo-lighthouse.jpg" alt="Stormy Lighthouse Spiral Ascent generated with MAGI 2.5" width="100%" />
</a>

- **Use Case**: Narrative short films, mood trailers, director camera-blocking storyboards.
- **Settings**: `MAGI 2.5` · `16:9` · `1080p` · `Native Audio ON`
- **Prompt**:
  ```text
  A lighthouse keeper in a heavy navy wool coat carries a glowing brass lantern up a wet stone spiral staircase. 0–3s Low tracking camera follows his boots; 3–6s Slow tilt up as rain lashes the arched sea window with muffled thunder.
  ```

---

### Case 3: Frame-Accurate Foley & High-Detail Physics (`16:9` · Text to Video)

> **Official Demo Video**: [▶ Watch `demo-forge.mp4` on ImagiVideo](https://imagivideo.app/video/magi/demo-forge.mp4)

<a href="https://imagivideo.app/video/magi/demo-forge.mp4">
  <img src="./assets/demo-forge.jpg" alt="Blacksmith Anvil Sparks and Synchronized Foley on ImagiVideo" width="100%" />
</a>

- **Use Case**: Brand craftsmanship stories, game trailers, synchronized metallic/fire foley demos.
- **Settings**: `MAGI 2.5` · `16:9` · `1080p` · `Native Audio ON`
- **Prompt**:
  ```text
  Medium close-up inside a stone forge. A bearded blacksmith in a worn leather apron strikes a white-hot iron ring on an anvil, sending embers across the lens in frame-accurate sync with sharp metallic hammer rings and roaring fire.
  ```

---

### Case 4: Lifestyle Photo-to-Video Animation (`Image to Video` · Keyframe Lock)

> **Official Demo Video**: [▶ Watch `demo-bowling.mp4` on ImagiVideo](https://imagivideo.app/video/magi/demo-bowling.mp4)

<a href="https://imagivideo.app/video/magi/demo-bowling.mp4">
  <img src="./assets/demo-bowling.jpg" alt="Retro Bowling Alley Image-to-Video Keyframe Motion on ImagiVideo" width="100%" />
</a>

- **Use Case**: Animating still brand photography into UGC social clips, lifestyle ads, and Reels/TikTok hooks.
- **Settings**: `MAGI 2.5` · `Image to Video (First Frame)` · `1080p` · `Native Audio ON`
- **Prompt**:
  ```text
  Starting from the reference photograph, two friends in vintage denim jackets laugh under warm neon lane lights as the speaker cradles a glossy red bowling ball, natural micro-expressions, rolling pins and lively alley ambience in the background.
  ```

---

### Case 5: Rack-Focus Sci-Fi Vault & Spatial Sound Design (`Prompt Spotlight`)

<img src="./assets/sci-fi-lab.webp" alt="Sci-Fi Research Vault Prompt Spotlight on ImagiVideo MAGI 2.5" width="100%" />

- **Use Case**: Visual art direction, atmospheric lighting studies, game & film look-dev.
- **Settings**: `MAGI 2.5` · `16:9` · `1080p` · `Native Audio ON`
- **Prompt**:
  ```text
  A teal-lit underground research vault with a dark mirror pool. An explorer in a matte white helmet with a glowing cyan visor stripe raises a signal flare under warm tungsten lamps. 0–3s Slow push-in on raindrops across the visor; 3–6s Rack focus to ripples breaking behind him. Low sub-bass hum, water drips, crisp flare crackle.
  ```

---

### Case 6: Luxury Commercial Product Film (`Image to Video` · Macro Lighting)

<img src="./assets/case-commercial-perfume.jpg" alt="Luxury Amber Glass Perfume Commercial Film Concept for ImagiVideo" width="100%" />

- **Use Case**: E-commerce hero banners, cosmetics & fragrance commercials, paid social A/B variations (render 4 camera hooks from a single product photo).
- **Recommended Settings**: `MAGI 2.5` or `Veo 3.1` · `16:9` / `9:16` · `1080p` · `Native Audio ON`
- **Prompt**:
  ```text
  Studio macro commercial shot of a minimalist frosted amber glass perfume bottle resting on wet black volcanic basalt rock. 0–3s Ultra-slow orbital dolly around the glass shoulders as golden rim light glides across specular reflections and mist drifts behind; 3–6s A single crystal droplet slides down the frosted glass. Soft airy crystalline shimmer and delicate water droplet chime.
  ```

---

### Case 7: Theatrical Anime & Stylized Rain Action (`Text to Video` / `Omni-Reference`)

<img src="./assets/case-anime-mecha-rain.jpg" alt="Theatrical Anime Rain Monorail Scene Concept for ImagiVideo" width="100%" />

- **Use Case**: Music videos, anime teasers, indie game trailers, stylized character-consistent storytelling.
- **Recommended Settings**: `MAGI 2.5` or `Seedance 2.5` · `16:9` · `1080p` · `Native Audio ON`
- **Prompt**:
  ```text
  High-detail theatrical anime shot at night on a neon-lit elevated monorail platform in pouring rain. A lone courier in a glowing yellow rain poncho stands near the edge holding a sealed aluminum case. 0–4s Medium wide shot with shimmering neon puddle reflections; 4–7s Express train headlights slice through the mist and rush past, whipping the poncho in the wind. Dense rainstorm, electric rail hum, passing train whoosh.
  ```

---

### Case 8: Architectural & Hospitality Cinema (`16:9` · Atmospheric Time-Lapse)

<img src="./assets/case-architecture-timelapse.jpg" alt="Nordic Cliffside Glass Pavilion Architectural Film Concept for ImagiVideo" width="100%" />

- **Use Case**: Real estate showcases, boutique hotel promos, architectural visualization walkthroughs.
- **Recommended Settings**: `MAGI 2.5` · `16:9` · `1080p` · `Native Audio ON`
- **Prompt**:
  ```text
  Wide architectural cinema shot of a cantilevered glass and cedar cliffside pavilion overlooking misty Nordic fjords at golden hour. 0–5s Smooth aerial glide toward the warm interior fireplace glow contrasting against cool twilight clouds sweeping across the valley; 5–10s Subtle shift into dusk as timber sconces illuminate the infinity terrace. Soft mountain wind, distant fjord water ambience, subtle fireplace crackle.
  ```

---

## Who Is ImagiVideo Built For?

| Brand & Marketing Teams | Filmmakers & Video Editors | Designers & Art Directors |
| :---: | :---: | :---: |
| <img src="./assets/gallery-1.jpg" alt="Commercial and UGC video workflows on ImagiVideo" width="260" /> | <img src="./assets/gallery-2.jpg" alt="Narrative cinema pre-viz workflows on ImagiVideo" width="260" /> | <img src="./assets/gallery-3.jpg" alt="Visual direction and motion design workflows on ImagiVideo" width="260" /> |
| **Commercial & UGC** — Generate studio lighting tests, specular product shots, and 4× vertical ad hooks from one product photo. | **Narrative Cinema** — Block 21:9 camera moves, test lip-synced dialogue timing, and direct 30s multi-shot sequences. | **Visual Direction** — Prototype motion physics for rain, glass, fabric, and rim lighting directly from moodboards. |

---

## How to Create a Video in 3 Steps

1. **Open the Studio**: Go to **[https://imagivideo.app/#workspace](https://imagivideo.app/#workspace)** and pick your engine (`MAGI 2.5`, `MAGI 2.5 Flash`, `MAGI 2`, `Seedance 2.5`, or `Veo 3.1`) and mode (`Text to Video`, `Image to Video`, or `Reference`).
2. **Direct Your Scene & Audio**: Write up to **8,000 characters** with timed camera beats (`0–3s`, `3–6s`), attach optional First/End frames or multimodal references, and toggle **Native Audio** on or off.
3. **Draft, Extend & Export**: Start with a fast **5-second draft** (`100 credits` on MAGI 2.5), extend seamlessly up to **30 seconds**, and download your **watermark-free 1080p MP4**.

---

## Prompt Engineering Guide & Template Library

To get consistent, film-grade output on **MAGI 2.5**, structure your prompt in **three layers**:

1. **Visual Setup**: Camera lens/framing + subject + environment + lighting palette (`35mm anamorphic`, `warm tungsten rim light`, `wet basalt`).
2. **Timed Camera Beats**: Break longer clips into explicit intervals (`0–3s slow push-in`, `3–6s rack focus to background`, `6–10s gentle pull-back`).
3. **Native Audio & Dialogue**: Specify foley, ambient room tone, and enclose any spoken lines in `"double quotes"` for phoneme-aligned lip-sync.

Browse our ready-to-copy prompt collections in this repository:
- 🎬 **[Cinema Storyboards & Narrative Templates](./prompts/cinema-storyboards.md)**
- 🛍️ **[Commercial Product & Performance Ad Templates](./prompts/commercial-product-ads.md)**
- 📱 **[Social & Short-Form Vertical (9:16) Templates](./prompts/social-short-form.md)**

---

## Pricing & Credits Overview

ImagiVideo uses transparent per-second credit billing (at `20 cr/s` on MAGI 2.5 1080p, a 5-second clip costs **100 credits**). Native audio adds **no extra surcharge**, and failed or rejected tasks are **automatically refunded**.

| Plan Type | Tiers Available | Credits Included | Highlights |
| :--- | :--- | :--- | :--- |
| **One-Time Credit Packs** | Starter (`$39.90`) · Creator (`$69.90`) · Business (`$139.90`) | `2,500` – `15,000 cr` | Credits never expire; commercial license on Creator/Business |
| **Monthly Subscriptions** | Basic (`$29.90/mo`) · Plus (`$59.90/mo`) · Pro (`$129.90/mo`) | `2,500` – `15,000 cr/mo` | Watermark-free 1080p MP4; commercial license on Plus/Pro |
| **Annual Subscriptions (33% Off)** | Basic (`$19.90/mo`) · Plus (`$39.90/mo`) · Pro (`$89.90/mo`) | `30,000` – `180,000 cr/yr` | Full annual credit quota unlocked on day one |

View full plan details at **[imagivideo.app/pricing](https://imagivideo.app/pricing)**.

---

## Model Comparison Guides

Comparing MAGI 2.5 against other leading AI video generators? Read the official technical breakdowns on ImagiVideo:

- [MAGI 2.5 vs Seedance 2.5](https://imagivideo.app/magi-2-5-vs-seedance-2-5)
- [MAGI 2.5 vs Kling 4](https://imagivideo.app/magi-2-5-vs-kling-4)
- [MAGI 2.5 vs Wan 3](https://imagivideo.app/magi-2-5-vs-wan-3)
- [MAGI 2.5 vs Veo 3.1](https://imagivideo.app/magi-2-5-vs-veo-3-1)
- [MAGI 2.5 vs MAGI 2](https://imagivideo.app/magi-2-5-vs-magi-2)

---

## Frequently Asked Questions (FAQ)

**1. What is MAGI 2.5 on ImagiVideo?**
MAGI 2.5 is the flagship AI video model available on [ImagiVideo](https://imagivideo.app), built on Sand.ai's MAGI model family. It generates native 1080p, 4–30 second videos with jointly synthesized synchronized audio and multimodal reference continuity.

**2. Does ImagiVideo support synchronized speech and sound effects?**
Yes. MAGI 2.5 generates video and audio tokens together in a single stream. Put spoken dialogue inside `"double quotes"` for lip-synced speech, and describe foley or room tone directly in your prompt. Native audio can be toggled on or off at no extra credit cost.

**3. What resolutions, durations, and aspect ratios are supported?**
All generations render at native **1080p Full HD (25 fps)** across 6 aspect ratios (`16:9`, `9:16`, `1:1`, `4:3`, `3:4`, `21:9`), from **4 to 30 seconds** in a single pass (`4–15s` on MAGI 2.5 Flash).

**4. Can I animate a still image or lock both start and end frames?**
Yes. Switch to **Image to Video** and upload a JPG, PNG, or WebP (up to 10 MB) as your **First Frame**, plus an optional **End Frame** to guide the exact ending composition.

**5. Are exported videos watermark-free and cleared for commercial use?**
Yes. All generated MP4s export without watermarks, and commercial usage rights are included with Creator/Business credit packs and Plus/Pro subscription plans.

**6. What happens if a generation fails?**
Any failed or rejected task automatically refunds the reserved credits back to your account.

---

## Official Links & Support

- **Official Website & Studio**: [https://imagivideo.app](https://imagivideo.app)
- **Pricing & Credits**: [https://imagivideo.app/pricing](https://imagivideo.app/pricing)
- **About ImagiVideo**: [https://imagivideo.app/about](https://imagivideo.app/about)
- **Support Contact**: `support@imagivideo.app`

---

<div align="center">
  <sub>Built for creators & filmmakers exploring <a href="https://imagivideo.app">ImagiVideo (MAGI 2.5)</a>. Contributions of new prompt templates and use cases are welcome!</sub>
</div>
