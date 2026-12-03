# Firstlight — Frontend Design & Motion Engineering

Authoritative UI/UX specification for `services/firstlight/client/`. Also mirrored in [`.agents/skills/firstlight-frontend-design/SKILL.md`](../../.agents/skills/firstlight-frontend-design/SKILL.md).

---

## 1. Visual Identity ("Ambient Zen & Morning Horizon")

Firstlight evokes the quiet clarity of early dawn (*firstlight*) with 4 native **Circadian Atmosphere Themes** switched via the **View Transitions API** circular reveal (`document.startViewTransition`):

1. **Dawn (`dawn`, Default):** Deep midnight slate (`#0E1626 → #0B111B → #070C14`), warm amber horizon glow (`#FBBF24`), horizon sky mist (`#38BDF8`), frosted glass (`rgba(19, 28, 43, 0.72)`).
2. **Daylight (`daylight` — Oceanic Teal Dark):** Crisp daytime dark lagoon teal (`#163035 → #10252A → #0B1B1F`), frosted teal glass (`rgba(21, 47, 53, 0.76)`), mint-white ink (`#F0FDFA`), seafoam turquoise accent (`#2DD4BF`), warm sand highlight (`#FCD34D`).
3. **Golden Dusk (`dusk`):** Indigo twilight (`#1E1530 → #131123 → #0B0B16`), warm terracotta sunset glow (`#FB923C`) + lavender highlight (`#C084FC`).
4. **Midnight (`midnight`):** Ultra-low-glare obsidian (`#090E17 → #060910 → #04060A`), cool moonlight ice-blue accent (`#7DD3FC`).

### Typography & Surface Rules
- **Fonts:** `Plus Jakarta Sans` (Hero Clock `Light`, Headings `SemiBold`), `Be Vietnam Pro` (UI & Vietnamese body copy), `JetBrains Mono` (`tabular-nums` for clock, keycaps, bangs).
- **Minimum Font Size:** Strictly `>= 12px` (`text-xs`).
- **Glass Specular Highlight:** All primary glass cards pair hairline `1px` borders with `inset 0 1px 0 var(--fl-specular)` and configurable `backdrop-filter: blur(var(--fl-blur))`.
- **Zero-Layout-Shift Scrollbars:** Symmetric `scrollbar-gutter: stable both-edges`, `5px` pill thumb, WCAG 1.4.11 contrast.

---

## 2. `HorizonLightField` v2 & 5-State Mouse FX Engine

- **Background Layer:** Boosted inverse-parallax dawn orbs (`--depth-x: -68px`), concentric horizon latitude arcs + sundial rays with cursor-illuminated spotlight mask (`520px` radius), and floating Zen artifacts/dawn stars with lerp-smoothed parallax inertia.
- **5-State Luminous `<canvas>` Engine (all physics in `useRef`, zero React state updates on `pointermove`):**
  1. **Move:** Velocity-scaled glowing comet light rays + 4-point dawn stars.
  2. **Fast Flick (`speed > 30px/frame`):** Directional Meteor Burst along flick vector.
  3. **Idle (`> 400ms` stationary):** 34 swarm particles converge into multi-ring elliptical orbits around the pointer with delicate filaments.
  4. **Hold (`pointerdown`):** Gravity Vortex spirals particles tightly into the cursor, ramping `holdCharge` (`0 → 1`) with contracting energy rings.
  5. **Release (`pointerup`):** Supernova 360° Scatter proportional to `holdCharge` + double concentric Zen water-drop ripples.
- **4 Switchable FX Presets (Hotkey `E`):** `Dawn Rays`, `Firefly`, `Constellation`, `Aurora Ribbon`.
- **UX & Battery Safety:** Softens canvas opacity (`0.35`) when pointer hovers text inputs, auto-sleeps RAF loop when pointer exits and particles settle, pauses immediately via header `Pause (M)` or `document.hidden`, and honors `prefers-reduced-motion`.

---

## 3. Core Interactive Components

- **Solar Clock Hero:** Live SVG solar trajectory curve (`05:54 → 17:38`) + rolling-digit clock.
- **Smart Omnibar:** Type-anywhere focus, instant Bang Chips (`!gh `, `!yt `, `!mdn `, `!ai `), Search Engine anchor popover (`z-30`/`z-50` layered cleanly above widgets), Quick Bangs row.
- **3 Spotlight Glass Cards:** Subtle 3D physical glass tilt (`±1.3°`, toggleable) + pointer radial border glow: *Tiêu điểm hôm nay*, *Ghi chú nhanh*, *Hệ sinh thái*.
- **Magnetic Speed Dial Dock:** Centered standalone bottom bar (`overflow-visible` preventing tooltip/popover clipping), parabolic wave magnification, floating tooltips, right-click anchor context menu, and quick add popover.
- **Overlays & Auth:** `AccountDrawer` (User icon in header: inline BFF Login/Register, profile info, Cache-First/Cloud Sync status & manual Cloud Pull), standalone `/login` page, `CustomizeDrawer` (`⌘,`), `CommandPalette` (`⌘K`), and `ThemeGalleryModal` (`4 Themes`).
