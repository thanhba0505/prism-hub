---
name: firstlight-frontend-design
description: Firstlight UI standards ('Ambient Zen & Morning Horizon' 4 Circadian themes, HorizonLightField v2 5-state mouse FX canvas, Solar Clock, Smart Omnibar bangs, 3D glass tilt, AccountDrawer BFF auth, and cache-first < 100ms render).
---

# Firstlight Frontend Design ("Ambient Zen & Morning Horizon")

Applies to `services/firstlight/client/`. Brand name is strictly **`Firstlight`**.

## 1. Circadian Atmosphere Themes & Typography

Support 4 native CSS-variable themes (`html[data-mood="dawn|daylight|dusk|midnight"]`) switched via View Transitions API circular reveal (`document.startViewTransition` with graceful fallback):
- **Dawn (`dawn`, Default):** `#0E1626 → #0B111B → #070C14`, Warm Amber (`#FBBF24`), Horizon Sky (`#38BDF8`), Glass `rgba(19, 28, 43, 0.72)`.
- **Daylight (`daylight` — Oceanic Teal Dark):** `#163035 → #10252A → #0B1B1F`, Mint-White Ink (`#F0FDFA`), Turquoise (`#2DD4BF`), Warm Sand (`#FCD34D`), Glass `rgba(21, 47, 53, 0.76)`.
- **Golden Dusk (`dusk`):** Indigo Twilight (`#1E1530 → #131123 → #0B0B16`), Sunset Terracotta (`#FB923C`), Lavender (`#C084FC`).
- **Midnight (`midnight`):** Deep Obsidian (`#090E17 → #060910 → #04060A`), Moonlight Sky (`#7DD3FC`).
- **Typography:** `Plus Jakarta Sans` (Clock Hero `Light`, Headings `SemiBold`), `Be Vietnam Pro` (`Regular`/`Medium`/`SemiBold`, full Vietnamese support), `JetBrains Mono` (`tabular-nums` for clock, keycaps, bangs). Strictly enforce min font size `>= 12px` (`text-xs`).

## 2. `HorizonLightField` v2 & 5-State Mouse FX Canvas

- **Layered Background:** Boosted inverse-parallax dawn orbs (`--depth-x: -68px`), concentric horizon latitude arcs + sundial rays with cursor spotlight mask (`520px`), and floating Zen artifacts/dawn stars with lerp-smoothed parallax inertia controlled by `--fl-motion-amp` (`0.3`–`1.5`).
- **5-State Luminous `<canvas>` Engine:** Keep all particle arrays, pointer coordinates, and RAF handles strictly inside `useRef` (zero React state updates on `pointermove`).
  - **Move:** Velocity-aligned comet rays + 4-point stars.
  - **Fast Flick:** Directional Meteor Burst.
  - **Idle (`> 3s`, 0.7s smoothstep glide):** 34 swarm orbiters converge briskly into multi-ring elliptical orbits + soft filaments.
  - **Hold (`pointerdown` on background):** Gravity Vortex spiral + charging energy core (no rings; blocks text selection while dragging).
  - **Release (`pointerup`):** Slow, floating 360° Supernova Scatter scaled by hold charge (no ripple rings).
- **4 Presets (Hotkey `E`):** `Dawn Rays`, `Firefly`, `Constellation`, `Aurora Ribbon`.
- **Mandatory Discipline:** Auto-sleep RAF when pointer exits and particles fade, soften canvas opacity over `<input>`/`<textarea>`, pause immediately via header Pause/Play (`M`) or `document.hidden`, and respect `prefers-reduced-motion`. Never use continuous idle starfields or scanlines.

## 3. Cache-First UX & Component Craft

- **Instant Render (`< 100ms`):** Hydrate immediately from safe `localStorage` snapshot (`firstlight:state:v1`, guarded with `try/catch` for sandboxed contexts) with zero loading spinner. Every change updates local cache immediately and debounces authenticated cloud sync (`PUT /api/v1/startpage/sync`, 600ms); repeat visits read cache directly without redundant `GET /startpage` unless on a fresh browser or manual Cloud Pull inside `AccountDrawer`.
- **Key Modules:**
  - `TopAmbientBar`: Brand mark, Circadian theme switcher (`4 Themes`), motion Pause/Play (`M`), Customize Drawer (`⌘,`), and minimal `UserRound` icon button (never render user photos or status dots on the main header; user photo displays strictly inside `AccountDrawer`). Standalone `/login` page shares `AuthForm`.
  - **Concise, Human-First Copy:** Follow `AGENTS.md` — keep buttons/checkboxes to 1–3 words (`Đăng nhập`, `Đăng ký`, `Đăng xuất`, `Ghi nhớ`, `Đồng bộ ngay`), keep status pills single-line (`whitespace-nowrap`), and never expose internal terms (`Cache-First`, `Local Cache`, `BFF`) in end-user copy.
  - `SolarClockHero`: Live SVG sun trajectory arc (`05:54 → 17:38`) + rolling-digit clock.
  - `SmartOmnibar`: Type-anywhere capture, live Bang Chips (`!gh`, `!yt`, `!mdn`, `!ai`), anchor Engine Popover (`relative z-30` wrapper + `z-50` dropdown above `AmbientWidgetsGrid` `z-10`).
  - `AmbientWidgetsGrid`: 3 specular glass cards (`Daily Focus`, `Quick Scratchpad`, `Prism Hub`) with toggleable 3D micro-tilt (`±1.3°`) and radial spotlight border.
  - `FloatingDock`: Centered bottom dock (`flex-wrap justify-center overflow-visible` so hover tooltips and popovers are never clipped), parabolic magnetic wave, right-click context popover, inline Add Bookmark form, zero `window.prompt()`/`alert()`/`confirm()`.
  - Keyboard shortcuts: `F` or `/` focus omnibar (`F` hint badge shown on SmartOmnibar), `⌘,` Customize Drawer, `T` cycle theme, `E` cycle mouse FX preset, `M` pause/play motion.
