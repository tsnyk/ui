# Design System: Monochrome

A minimal interface style in the spirit of shadcn/ui and Vercel. Black, white and neutral grays do all the work. Hierarchy comes from contrast, type weight and spacing, not from hue.

**Stack:** React, Tailwind CSS v4, shadcn/ui, Geist, Lucide icons.

## 1. Principles

1. **The accent is contrast.** The primary action is near-black on light and near-white on dark. There is no brand hue.
2. **Borders before shadows.** Separate surfaces with a 1px line. Only floating layers cast a shadow.
3. **One primary action per view.** Everything else is outline, secondary or ghost.
4. **Quiet by default.** Color, motion and weight appear only when they carry information.
5. **Light and dark are equals.** Use tokens everywhere, so both themes work without extra classes.

**The single exception to monochrome** is red, used only for errors and destructive actions.

## 2. Color tokens

Paste into `globals.css`. All grays have zero chroma, so they never drift warm or cool.

```css
@import "tailwindcss";

@custom-variant dark (&:is(.dark *));

:root {
  color-scheme: light;
  --radius: 0.5rem;

  --background: oklch(1 0 0);
  --foreground: oklch(0.145 0 0);
  --card: oklch(1 0 0);
  --card-foreground: oklch(0.145 0 0);
  --popover: oklch(1 0 0);
  --popover-foreground: oklch(0.145 0 0);

  --primary: oklch(0.205 0 0);
  --primary-foreground: oklch(0.985 0 0);
  --secondary: oklch(0.97 0 0);
  --secondary-foreground: oklch(0.205 0 0);
  --muted: oklch(0.97 0 0);
  --muted-foreground: oklch(0.5 0 0);
  --accent: oklch(0.97 0 0);
  --accent-foreground: oklch(0.205 0 0);

  --destructive: oklch(0.577 0.245 27.325);
  --destructive-foreground: oklch(0.985 0 0);

  --border: oklch(0.922 0 0);
  --input: oklch(0.922 0 0);
  --ring: oklch(0.205 0 0);

  --chart-1: oklch(0.205 0 0);
  --chart-2: oklch(0.439 0 0);
  --chart-3: oklch(0.6 0 0);
  --chart-4: oklch(0.75 0 0);
  --chart-5: oklch(0.87 0 0);

  --sidebar: oklch(0.985 0 0);
  --sidebar-foreground: oklch(0.145 0 0);
  --sidebar-primary: oklch(0.205 0 0);
  --sidebar-primary-foreground: oklch(0.985 0 0);
  --sidebar-accent: oklch(0.955 0 0);
  --sidebar-accent-foreground: oklch(0.205 0 0);
  --sidebar-border: oklch(0.922 0 0);
  --sidebar-ring: oklch(0.205 0 0);
}

.dark {
  color-scheme: dark;

  --background: oklch(0.145 0 0);
  --foreground: oklch(0.985 0 0);
  --card: oklch(0.175 0 0);
  --card-foreground: oklch(0.985 0 0);
  --popover: oklch(0.205 0 0);
  --popover-foreground: oklch(0.985 0 0);

  --primary: oklch(0.922 0 0);
  --primary-foreground: oklch(0.205 0 0);
  --secondary: oklch(0.269 0 0);
  --secondary-foreground: oklch(0.985 0 0);
  --muted: oklch(0.269 0 0);
  --muted-foreground: oklch(0.708 0 0);
  --accent: oklch(0.269 0 0);
  --accent-foreground: oklch(0.985 0 0);

  --destructive: oklch(0.704 0.191 22.216);
  --destructive-foreground: oklch(0.145 0 0);

  --border: oklch(1 0 0 / 10%);
  --input: oklch(1 0 0 / 15%);
  --ring: oklch(0.922 0 0);

  --chart-1: oklch(0.985 0 0);
  --chart-2: oklch(0.8 0 0);
  --chart-3: oklch(0.64 0 0);
  --chart-4: oklch(0.49 0 0);
  --chart-5: oklch(0.36 0 0);

  --sidebar: oklch(0.175 0 0);
  --sidebar-foreground: oklch(0.985 0 0);
  --sidebar-primary: oklch(0.922 0 0);
  --sidebar-primary-foreground: oklch(0.205 0 0);
  --sidebar-accent: oklch(0.269 0 0);
  --sidebar-accent-foreground: oklch(0.985 0 0);
  --sidebar-border: oklch(1 0 0 / 10%);
  --sidebar-ring: oklch(0.922 0 0);
}

@theme inline {
  --font-sans: var(--font-geist-sans), ui-sans-serif, system-ui, sans-serif;
  --font-mono: var(--font-geist-mono), ui-monospace, monospace;

  --radius-sm: calc(var(--radius) - 4px);
  --radius-md: calc(var(--radius) - 2px);
  --radius-lg: var(--radius);
  --radius-xl: calc(var(--radius) + 4px);

  --color-background: var(--background);
  --color-foreground: var(--foreground);
  --color-card: var(--card);
  --color-card-foreground: var(--card-foreground);
  --color-popover: var(--popover);
  --color-popover-foreground: var(--popover-foreground);
  --color-primary: var(--primary);
  --color-primary-foreground: var(--primary-foreground);
  --color-secondary: var(--secondary);
  --color-secondary-foreground: var(--secondary-foreground);
  --color-muted: var(--muted);
  --color-muted-foreground: var(--muted-foreground);
  --color-accent: var(--accent);
  --color-accent-foreground: var(--accent-foreground);
  --color-destructive: var(--destructive);
  --color-destructive-foreground: var(--destructive-foreground);
  --color-border: var(--border);
  --color-input: var(--input);
  --color-ring: var(--ring);
  --color-chart-1: var(--chart-1);
  --color-chart-2: var(--chart-2);
  --color-chart-3: var(--chart-3);
  --color-chart-4: var(--chart-4);
  --color-chart-5: var(--chart-5);
  --color-sidebar: var(--sidebar);
  --color-sidebar-foreground: var(--sidebar-foreground);
  --color-sidebar-primary: var(--sidebar-primary);
  --color-sidebar-primary-foreground: var(--sidebar-primary-foreground);
  --color-sidebar-accent: var(--sidebar-accent);
  --color-sidebar-accent-foreground: var(--sidebar-accent-foreground);
  --color-sidebar-border: var(--sidebar-border);
  --color-sidebar-ring: var(--sidebar-ring);
}

@layer base {
  * {
    @apply border-border;
  }
  body {
    @apply bg-background text-foreground font-sans antialiased;
  }
}
```

### Usage

| Token | Use for |
|---|---|
| `foreground` | Headings, body text, active icons |
| `muted-foreground` | Descriptions, metadata, placeholders, idle icons |
| `primary` | The main action, checked controls, progress fill |
| `secondary` / `muted` | Quiet fills: badges, code, skeletons, tab tracks |
| `accent` | Hover and selected rows. This is a gray, not a brand color |
| `border` / `input` | Hairlines / form control outlines |
| `destructive` | Errors and irreversible actions only |

## 3. Typography

Geist Sans for the interface. Geist Mono for code, IDs, hashes, shortcuts and timestamps.

```tsx
import { Geist, Geist_Mono } from "next/font/google";

const sans = Geist({ variable: "--font-geist-sans", subsets: ["latin"] });
const mono = Geist_Mono({ variable: "--font-geist-mono", subsets: ["latin"] });

// <html className={`${sans.variable} ${mono.variable}`}>
```

| Role | Classes |
|---|---|
| Display (marketing only) | `text-4xl md:text-6xl font-semibold tracking-tighter text-balance` |
| Page title | `text-2xl font-semibold tracking-tight` |
| Section title | `text-lg font-semibold tracking-tight` |
| Card title | `text-base font-medium` |
| UI text and labels | `text-sm` / `text-sm font-medium` |
| Long-form body | `text-base leading-7 text-pretty max-w-prose` |
| Caption | `text-xs text-muted-foreground` |
| Number | `tabular-nums` |

- Use weights 400, 500 and 600 only.
- Use sentence case everywhere. No all-caps labels.
- Apply tight tracking only to Latin text at `text-lg` and above.
- For other scripts, add a matching font after Geist in `--font-sans`, such as IBM Plex Sans Thai or Noto Sans JP. Keep tracking normal and use looser line height.

## 4. Spacing and layout

Use the 4px scale. Prefer `gap-*` on the parent over margins on children.

| Context | Value |
|---|---|
| Icon to text | `gap-2` |
| Label to control | `gap-2` |
| Between form fields | `gap-6` |
| Card padding | `p-6`, or `p-4` when dense |
| Between cards | `gap-4` |
| Between page sections | `gap-8` in apps, `py-24` in marketing |

- **App content:** `mx-auto w-full max-w-6xl px-4 md:px-6`
- **Settings and forms:** `max-w-2xl`
- **Header:** `h-14`, bottom border, sticky
- **Sidebar:** 256px, `bg-sidebar`, right border. Becomes a sheet below `md`
- **Alignment:** left-align content. Center only empty states and marketing heroes

## 5. Shape and elevation

| Element | Radius | Shadow |
|---|---|---|
| Badge, checkbox, kbd | `rounded-sm` (4px) | None |
| Button, input, menu item | `rounded-md` (6px) | None |
| Card, table frame, alert | `rounded-lg` (8px) | None |
| Popover, menu | `rounded-lg` (8px) | `shadow-md` |
| Dialog | `rounded-xl` (12px) | `shadow-lg` |
| Avatar, switch, status dot | `rounded-full` | None |

In dark mode, depth comes from lighter surfaces: `background`, then `card`, then `popover`.

## 6. Components

Start from the stock shadcn/ui component, then apply these rules.

### Focus

Use one solid ring on every interactive element. This replaces the softer stock ring.

```
outline-none focus-visible:ring-2 focus-visible:ring-ring
focus-visible:ring-offset-2 focus-visible:ring-offset-background
```

### Button

| Variant | Classes | Use |
|---|---|---|
| `default` | `bg-primary text-primary-foreground hover:bg-primary/90` | One per view |
| `outline` | `border border-input bg-background hover:bg-accent` | Standard action |
| `secondary` | `bg-secondary text-secondary-foreground hover:bg-secondary/80` | Supporting action |
| `ghost` | `hover:bg-accent hover:text-accent-foreground` | Toolbars, icon buttons |
| `link` | `text-foreground underline-offset-4 hover:underline` | Inline only |
| `destructive` | `bg-destructive text-destructive-foreground hover:bg-destructive/90` | Final confirmation |

- Sizes: `h-8` small, `h-9` default, `h-10` large. Icons are `size-4`.
- Loading: disable the button, show a spinner, keep the label and width.
- Labels start with a verb: "Create project", not "Submit".

### Input, textarea, select

- `h-9 rounded-md border border-input bg-transparent px-3`
- Text: `text-base md:text-sm`, which stops iOS from zooming on focus.
- Always show a label above the field. A placeholder is an example, never the label.
- Error: set `aria-invalid`, use `border-destructive`, and put a `text-sm text-destructive` message below.

### Card

```tsx
<div className="rounded-lg border bg-card p-6 text-card-foreground">
  <h3 className="text-base font-medium">Usage</h3>
  <p className="mt-1 text-sm text-muted-foreground">Current billing period</p>
  <p className="mt-6 text-2xl font-semibold tracking-tight tabular-nums">12,480</p>
</div>
```

- Do not nest cards. Divide the inside with `border-t` or spacing.
- If the whole card is a link, use `hover:bg-accent/50`. Never lift or scale it.

### Badge and status

Status must read without color. Pair a dot or icon with a word.

| State | Treatment |
|---|---|
| Active, ready | Solid `bg-foreground` dot and label |
| In progress | Spinner and label |
| Idle, draft | Hollow dot (`border border-muted-foreground`) and muted label |
| Failed | `text-destructive` icon and label |

### Table

- Frame with `rounded-lg border`. Use horizontal dividers only, no zebra stripes.
- Header: `h-10 text-sm font-medium text-muted-foreground`
- Row: `hover:bg-muted/50`. Selected: `bg-muted`.
- Right-align numbers with `tabular-nums`. Put row actions last, in a ghost icon menu.
- On small screens, scroll inside the frame or switch to a stacked list.

### Navigation

- Idle: `text-muted-foreground`. Hover: `text-foreground`.
- Active: `bg-accent text-accent-foreground font-medium`, with `aria-current="page"`.
- Page tabs use a 2px `foreground` underline. Segmented controls use a `muted` track with a `background` thumb.

### Dialog

- Overlay `bg-black/50`, width `max-w-md`, padding `p-6`.
- Title, one-line description, content, then actions aligned right with the primary last.
- For destructive confirmations, name the object and the consequence.
- Use a drawer for long forms on mobile.

### Toast, empty and loading

- **Toast:** `popover` surface with a border. One sentence, plus Undo when possible.
- **Empty:** icon, title, one sentence, one action. Use `rounded-lg border border-dashed p-12`.
- **Loading:** skeletons in `bg-muted` that match the final layout. Use spinners only inside controls.

### Charts

- Use `chart-1` to `chart-5` in order, with the most important series first.
- Show at most three lines. Tell them apart with direct labels and dash patterns as well as shade.
- Use horizontal gridlines in `border`, and no chart frame.
- `chart-4` and `chart-5` are faint in places, so use them for fills with a visible label, never for thin lines.

## 7. Icons and imagery

- Lucide only, `size-4` in controls and `size-5` standalone, stroke 1.5 to 2.
- Icons inherit `currentColor`. Do not put them in tinted circles.
- Icon-only buttons need an `aria-label` and a tooltip.
- Photos, avatars and product screenshots may keep their own color.
- No gradients, glows or decorative blobs. For texture, use a faint dot or line grid in `border`.

## 8. Motion

| Interaction | Duration | Easing |
|---|---|---|
| Hover, press | 100-150ms | `ease-out` |
| Menu, popover, tooltip | 150ms | `ease-out`, fade with scale from 0.98 |
| Dialog, sheet | 200-250ms | `ease-out` |

Animate `opacity` and `transform` only, apart from color changes on hover. No bounce, parallax or scroll reveals. Honor `prefers-reduced-motion`.

## 9. Accessibility

- Body text meets 4.5:1 contrast. `muted-foreground` passes on both `background` and `muted`.
- Never place `muted-foreground` at reduced opacity.
- The hairline `input` border is below 3:1 by design, so visible labels are required. For strict WCAG 1.4.11 compliance, set `--input` to `oklch(0.65 0 0)` in light and `oklch(0.52 0 0)` in dark.
- Touch targets are at least 44px on touch devices. Extend the hit area rather than the visual size.
- Everything works by keyboard, and focus is always visible.
- Links inside paragraphs are underlined, since color cannot mark them.

## 10. Do and don't

| Do | Don't |
|---|---|
| `bg-background`, `text-muted-foreground` | `bg-white`, `text-gray-500`, hex values |
| Tokens that adapt to both themes | `dark:` color overrides in each component |
| Weight and spacing for hierarchy | Extra colors or boxes for hierarchy |
| One solid button | Several primary buttons side by side |
| Red for failure and deletion | Red, green or blue as decoration |
| 1px borders on static surfaces | Shadows on cards |

## 11. Instructions for AI agents

Follow these when generating UI in this project:

1. Use existing shadcn/ui components before writing new ones.
2. Use semantic tokens only. No hex values and no Tailwind palette colors such as `zinc-500` or `blue-600`.
3. Introduce no hue other than `destructive`.
4. Use one `default` button per view.
5. Cover the hover, focus, disabled, loading, empty and error states.
6. Check the result in light and dark, at 375px and 1280px wide.
7. When unsure, remove the decoration.
