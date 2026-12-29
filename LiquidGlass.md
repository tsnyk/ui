# LiquidGlass.md — AI Agent Reference for React Web, Next.js & `shadcn/ui`

This document guides AI coding agents implementing **Apple / iOS-style Liquid Glass** interfaces in **React Web**, **Next.js (App Router)**, and **`shadcn/ui`** projects.

> **Scope:** React Web + Next.js + Tailwind CSS + `shadcn/ui` only. Do **not** recommend or install React Native packages (such as `@callstack/liquid-glass`) for web projects.

---

## 1. What Defines True iOS Liquid Glass (vs. Classic Glassmorphism)

Do not confuse classic CSS glassmorphism with iOS Liquid Glass:

- **Classic Glassmorphism:** Static semi-transparent background + `backdrop-filter: blur()` + thin white border.
- **iOS Liquid Glass:** Simulates physical optical glass over live content:
  - **Refraction & Edge Bending:** Background pixels bend near curved edges (via WebGL2 shaders or SVG `feDisplacementMap` filters).
  - **Chromatic Dispersion:** Subtle RGB color separation along high-curvature edges.
  - **Specular Rim Lighting:** Dynamic edge highlights that react to pointer movement or virtual light sources.
  - **Spring / Jelly Physics:** Tactile press, drag, hover, and morph transitions.

When asked for an "iOS Liquid Glass" UI, prefer libraries with **real optical refraction** (Section 2) over simple `backdrop-blur` utilities.

---

## 2. Top 5 Recommended Libraries (Ranked by iOS Visual Fidelity)

### 1. `bilalgursen/liquid-glass` — *Closest iOS Control Physics & Lens Feel*
- **Repository:** https://github.com/bilalgursen/liquid-glass
- **Tech Stack:** React 19, Tailwind CSS v4, WebGL2 refracting lenses, spring physics (MIT license).
- **`shadcn/ui` Integration:** Installs via the `shadcn` CLI registry (`https://liquidglass.onemorethink.dev/r/...`, e.g. `npx shadcn@latest add https://liquidglass.onemorethink.dev/r/liquid-glass.json`).
- **Key Components:** `GlassButton` (Press), `GlassActionButton` (Merge), `GlassTabs` (Travel), `GlassBadge` (Flow), `GlassSlideToConfirm` (Drag), `GlassCard` (Hold), sliders, toggles, date pickers, dialogs, and menus.
- **Use When:** The user wants authentic iOS 26 interactive glass controls with physical press/drag/merge animations.

### 2. LiquiKit — *Best Complete iOS-Style Component Suite*
- **Website:** https://liquikit.dev
- **Tech Stack:** Base UI headless primitives + physically based refraction engine + cross-browser fallback scoping.
- **`shadcn/ui` Integration:** Installs via the `shadcn` CLI directly into your codebase.
- **Key Components:** 32+ accessible components including buttons, switches, sliders, segmented controls, sheets, menus, tabs, and dialogs.
- **Use When:** The project needs a broad, accessible (`Base UI`) component kit with genuine refraction across Chrome, Safari, and Firefox.

### 3. Liquefy UI (`@liquefy-ui/react`) — *Best Next.js RSC + WebGL/SVG Hybrid*
- **Website:** https://liquefy-ui.com
- **Tech Stack:** TypeScript, WebGL edge refraction, SVG displacement maps, pointer-driven jelly spring physics, Base UI primitives.
- **`shadcn/ui` Integration:** Compatible with React Server Components (RSC), Next.js, and `shadcn` registries (`npx shadcn@latest add @liquefy-ui/...`). Also includes an experimental `@liquefy-ui/lab` package and an MCP server option.
- **Use When:** Building a Next.js App Router application that needs interactive spring physics, WebGL/SVG optics, and `shadcn` registry ergonomics.

### 4. Glass UI by Crenspire — *Best Drop-In `shadcn/ui` Replacement Pack*
- **Website:** https://crenspire.com
- **Tech Stack:** Tailwind CSS, Radix UI / Base UI, Framer Motion.
- **`shadcn/ui` Integration:** Designed as 50+ drop-in replacements via the `shadcn` CLI (`pnpm dlx shadcn@latest add @glass-ui/button`).
- **Key Visuals:** Optical refraction, chromatic dispersion, and light-tracking specular rims.
- **Use When:** Upgrading an existing `shadcn/ui` codebase with 50+ ready-made glass components without rewriting component APIs.

### 5. `@samasante/liquid-glass` — *Best Headless Lens Wrapper for Existing `shadcn/ui`*
- **Repository:** https://github.com/samasante/liquid-glass
- **Live Demo & Docs:** https://glass.samasante.com
- **Install:** `npm i @samasante/liquid-glass`
- **Tech Stack:** Zero runtime dependencies (React & React DOM peer deps only). Uses live DOM SVG displacement (`filter: url()`) so text underneath remains selectable and links stay clickable.
- **Cross-Browser Support:** Works across Chrome, Safari, and Firefox with graceful degradation.
- **Use When:** You want to keep standard `shadcn/ui` components (e.g., `Card`, `Button`, `Badge`, nav pills) and wrap or style them with a customizable `<Glass>` lens (`optics` prop + Tailwind classes).

---

## 3. Additional Verified Sources (Extended `shadcn/ui` & React Web Ecosystem)

Use these when the user needs extra landing-page effects, Tailwind v4 templates, or alternative design tokens:

| Name | Link | Best For |
| :--- | :--- | :--- |
| **Ein UI** | https://ui.eindev.ir | React 19 + Next.js App Router + Tailwind v4 + Radix UI `shadcn` source-first components |
| **Cult UI** | https://cult-ui.com | `shadcn` CLI blocks like `@cult-ui/distorted-glass`, fluted glass, and Motion landing blocks |
| **Sera UI** | https://seraui.com | Copy-ready Next.js + Tailwind components including a Shadcn Liquid Glass surface |
| **Glin UI** | https://github.com/glincker/glinui | 50+ Radix + Tailwind primitives (`@glinui/ui`, `@glinui/tokens`) with 7 variants (`liquid`, `glass`, `matte`, `glow`) |
| **OpenGlass UI** | https://github.com/moekoelueker/open-glass-ui | Zero-runtime-dependency CSS/SVG/WebGL2 Liquid Glass UI system focused on accessibility |
| **React Bits** | https://reactbits.dev | Interactive hero components (**Fluid Glass** 3D cursor-tracking lens & **Glass Surface**) |
| **21st.dev** | https://21st.dev | Community `shadcn` registry directory for browsing & installing individual liquid glass cards/navbars |
| **shadcn-glass-ui-library** | https://github.com/artyhoo/shadcn-glass-ui-library | Dedicated glassmorphism extension library for `shadcn/ui` |

---

## 4. Agent Selection Guide

Follow this decision order when choosing a library for a user's project:

1. **User wants exact iOS 26 controls (switches, segmented tabs, drag-to-confirm, pressable pills):**
   -> Use **`bilalgursen/liquid-glass`** (if React 19 + Tailwind v4) or **LiquiKit** (if Base UI + cross-browser fallbacks are priority).
2. **User wants a full Next.js + `shadcn/ui` app UI kit (50+ primitives, forms, dialogs, menus):**
   -> Use **Glass UI (Crenspire)**, **Liquefy UI**, or **Ein UI** (for Tailwind v4 + React 19).
3. **User already has `shadcn/ui` components and only wants a true refraction wrapper:**
   -> Use **`@samasante/liquid-glass`** (`<Glass>`).
4. **User wants a 3D hero/showcase centerpiece:**
   -> Use **React Bits (`Fluid Glass`)** or **Cult UI (`@cult-ui/distorted-glass`)**.

---

## 5. `shadcn/ui` Detection & Integration Protocol

Before installing any package or writing glass components, **inspect the repository for an existing `shadcn/ui` setup**.

### How to Detect `shadcn/ui`
Look for any of the following indicators:
- `components.json` at the workspace/app root (contains `rsc`, `tsx`, `tailwind`, and `aliases` like `@/components/ui` and `@/lib/utils`).
- `components/ui/` directory containing primitive components (`button.tsx`, `card.tsx`, `dialog.tsx`, etc.).
- `lib/utils.ts` (or `.js`) exporting the `cn()` helper (`clsx` + `tailwind-merge`).
- `package.json` dependencies such as `@radix-ui/*` or `@base-ui/*`, `class-variance-authority`, `clsx`, `tailwind-merge`, and `lucide-react`.

### What to Do When `shadcn/ui` Is Detected
1. **Read `components.json` First:**
   - Respect the project's configured `aliases` (do not hardcode `@/components/ui` or `@/lib/utils` if customized).
   - Check `rsc`: if `true` (Next.js App Router), ensure interactive Liquid Glass components include `"use client"` at the top.
   - Check the package manager lockfile (`pnpm-lock.yaml`, `bun.lockb`, `yarn.lock`, `package-lock.json`) and use the matching runner (`pnpm dlx shadcn@latest add ...`, `npx shadcn@latest add ...`, etc.).
2. **Check Tailwind CSS Version (`package.json`):**
   - **Tailwind v4:** Libraries like **`bilalgursen/liquid-glass`** and **`Ein UI`** integrate natively with CSS-first Tailwind v4 setups.
   - **Tailwind v3:** Prefer **`LiquiKit`**, **`Glass UI (Crenspire)`**, **`Liquefy UI`**, or **`@samasante/liquid-glass`** (check registry CSS variables before adding).
3. **Prefer `shadcn` Registry Installs Over Opaque Packages:**
   - Pull editable source components into `components/ui/` via `shadcn` CLI (`bilalgursen/liquid-glass`, `LiquiKit`, `Liquefy UI`, `Glass UI`, `Ein UI`, `Cult UI`) rather than installing closed UI bundles.
4. **Do Not Overwrite Customized `components/ui/*` Silently:**
   - If `button.tsx`, `card.tsx`, or `dialog.tsx` already exist, **do not overwrite them** without asking or confirming user intent.
   - Instead, either:
     - Add an opt-in `glass` / `liquid` variant using `cva` and `cn()` inside the existing component,
     - Create separate files (e.g., `liquid-button.tsx`, `liquid-card.tsx`), or
     - Wrap existing `shadcn/ui` components with `@samasante/liquid-glass` (`<Glass>`).
5. **Preserve Primitive Compatibility (Radix UI vs. Base UI):**
   - Standard `shadcn/ui` traditionally uses `@radix-ui/*` (and newer setups may use `@base-ui/*`). Note that **LiquiKit** and **Liquefy UI** use Base UI primitives—keep imports clean and avoid mixing conflicting slot/asChild vs. `render` prop conventions in the same component.
6. **Preserve Theme Tokens & Dark Mode:**
   - Keep `shadcn/ui` CSS variables (`--foreground`, `--border`, `--ring`) and `dark:` classes intact so Liquid Glass surfaces adapt cleanly across light and dark themes.

---

## 6. Implementation Rules for Next.js (App Router) + `shadcn/ui`

1. **Mark Interactive Glass Components `"use client"`:**
   - WebGL2 contexts, SVG displacement filter DOM refs, pointer tracking, and Framer Motion / spring physics cannot run in React Server Components.
   - Keep page layouts as Server Components and isolate interactive glass wrappers/controls in `"use client"` files.
2. **Ensure High-Contrast Backgrounds Behind Glass:**
   - Refraction and blur become invisible over flat solid white (`#fff`) or flat black (`#000`) surfaces. Always test glass components over gradients, photography, illustrations, or textured UI content.
3. **Respect Browser Engine Differences:**
   - Full SVG `feDisplacementMap` backdrop refraction has deepest support in Chromium-based browsers (Chrome, Edge, Arc).
   - Always verify Safari (WebKit) and Firefox rendering, and ensure CSS `backdrop-blur-*` + translucent border fallbacks remain intact.
4. **Preserve Accessibility:**
   - Maintain readable text contrast over dynamic backgrounds (use subtle scrims/tints when text sits over bright imagery).
   - Do not strip keyboard focus rings or ARIA attributes—prefer libraries built on **Base UI** or **Radix UI**.
5. **Control GPU/Shader Budget:**
   - Avoid mounting dozens of independent WebGL2 canvases inside long scrollable lists. Use WebGL lenses selectively on hero controls, floating bars, modals, or active pills, and use lightweight CSS/SVG glass for dense list cards.

---

## 7. Reference Snippets

### Wrapping a `shadcn/ui` Control with `@samasante/liquid-glass`
```tsx
"use client";

import { Glass } from "@samasante/liquid-glass";

export function LiquidGlassPill({ children }: { children: React.ReactNode }) {
  return (
    <Glass
      style={{
        background: "rgba(255, 255, 255, 0.18)",
        borderRadius: 9999,
        padding: "10px 20px",
      }}
    >
      {children}
    </Glass>
  );
}
```

### Lightweight Tailwind CSS Fallback Surface (When WebGL / SVG Refraction Is Unavailable)
```tsx
import * as React from "react";
import { cn } from "@/lib/utils";

export function GlassFallbackCard({
  children,
  className,
}: {
  children: React.ReactNode;
  className?: string;
}) {
  return (
    <div
      className={cn(
        "relative overflow-hidden rounded-3xl",
        "bg-white/10 dark:bg-black/20",
        "backdrop-blur-xl backdrop-saturate-150",
        "border border-white/25 dark:border-white/10",
        "shadow-[0_8px_32px_0_rgba(0,0,0,0.3)]",
        className
      )}
    >
      <div className="pointer-events-none absolute inset-0 bg-gradient-to-br from-white/25 via-transparent to-transparent" />
      <div className="relative z-10">{children}</div>
    </div>
  );
}
```
