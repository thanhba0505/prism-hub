---
name: firstlight-frontend-design
description: Firstlight UI standards ('Ambient Zen & Morning Horizon' 4 Circadian themes, HorizonLightField v2 5-state mouse FX canvas, Solar Clock, Smart Omnibar bangs, 3D glass tilt, Web Audio focus soundscapes, and local-first < 100ms render).
---

# Firstlight Frontend Design ("Ambient Zen & Morning Horizon")

Applies to `services/firstlight/client/`. Brand name is strictly **`Firstlight`**.

## 1. Circadian Atmosphere Themes & Typography

Support 4 native CSS-variable themes (`html[data-mood="dawn|daylight|dusk|midnight"]`) switched via View Transitions API circular reveal (`document.startViewTransition` with graceful fallback):
- **Dawn (`dawn`, Default):** `#0E1626 → #0B111B → #070C14`, Warm Amber (`#FBBF24`), Horizon Sky (`#38BDF8`), Glass `rgba(19, 28, 43, 0.72)`.
- **Daylight (`daylight`):** Warm Alabaster Paper (`#FBF7EE → #F6F4EF → #EEF1F7`), Deep Ink (`#0F172A`), Morning Amber (`#D97706`), Glass `rgba(255, 255, 255, 0.84)`.
- **Golden Dusk (`dusk`):** Indigo Twilight (`#1E1530 → #131123 → #0B0B16`), Sunset Terracotta (`#FB923C`), Lavender (`#C084FC`).
- **Midnight (`midnight`):** Deep Obsidian (`#090E17 → #060910 → #04060A`), Moonlight Sky (`#7DD3FC`).
- **Typography:** `Plus Jakarta Sans` (Clock Hero `Light`, Headings `SemiBold`), `Be Vietnam Pro` (`Regular`/`Medium`/`SemiBold`, full Vietnamese support), `JetBrains Mono` (`tabular-nums` for clock, keycaps, bangs). Strictly enforce min font size `>= 12px` (`text-xs`).

## 2. `HorizonLightField` v2 & 5-State Mouse FX Canvas

- **Layered Background:** Boosted inverse-parallax dawn orbs (`--depth-x: -68px`), concentric horizon latitude arcs + sundial rays with cursor spotlight mask (`520px`), and floating Zen artifacts/dawn stars with lerp-smoothed parallax inertia controlled by `--fl-motion-amp` (`0.3`–`1.5`).
- **5-State Luminous `<canvas>` Engine:** Keep all particle arrays, pointer coordinates, and RAF handles strictly inside `useRef` (zero React state updates on `pointermove`).
  - **Move:** Velocity-aligned comet rays + 4-point stars.
  - **Fast Flick:** Directional Meteor Burst.
  - **Idle (`> 400ms`):** 34 swarm orbiters converge into multi-ring elliptical orbits + filaments.
  - **Hold (`pointerdown`):** Gravity Vortex spiral + charging energy core + contracting rings.
  - **Release (`pointerup`):** 360° Supernova Scatter scaled by hold charge + double concentric Zen water-drop ripples.
- **4 Presets (Hotkey `E`):** `Dawn Rays`, `Firefly`, `Constellation`, `Aurora Ribbon`.
- **Mandatory Discipline:** Auto-sleep RAF when pointer exits and particles fade, soften canvas opacity over `<input>`/`<textarea>`, pause immediately via header Pause/Play (`M`) or `document.hidden`, and respect `prefers-reduced-motion`. Never use continuous idle starfields or scanlines.

## 3. Local-First UX & Component Craft

- **Instant Render (`< 100ms`):** Hydrate immediately from safe `localStorage` snapshot (`firstlight:state:v1`, guarded with `try/catch` for sandboxed contexts) with zero loading spinner. Debounce authenticated cloud sync (`PUT /api/v1/startpage/sync`) in the background.
- **Key Modules:**
  - `SolarClockHero`: Live SVG sun trajectory arc (`05:54 → 17:38`) + rolling-digit clock.
  - `SmartOmnibar`: Type-anywhere capture, live Bang Chips (`!gh`, `!yt`, `!mdn`, `!ai`), anchor Engine Popover.
  - `AmbientWidgetsGrid`: 3 specular glass cards with toggleable 3D micro-tilt (`±1.3°`), radial spotlight border, and staggered workspace swap.
  - `FloatingDock`: Parabolic magnetic wave, floating tooltips, right-click context popover, zero `window.prompt()`/`alert()`/`confirm()`.
  - `FocusAudioCapsule`: Working 25:00 Pomodoro + Web Audio API synthesized Rain / Wind / Brown Noise (zero external audio files).
  - Keyboard shortcuts: `1`–`4` workspaces, `/` focus omnibar, `⌘K` Command Palette, `⌘,` Customize Drawer, `T` cycle theme, `E` cycle mouse FX preset, `M` pause/play motion, `Z` Zen Mode.
