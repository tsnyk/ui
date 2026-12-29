# Design Instructions: Clean Organization and Product Sites

Use this guide when creating a polished organization homepage or product landing page. Treat it as reusable design direction and adapt it to the product and content in the current project. Do not reproduce another site's exact page, copy, assets, or branding.

## Ask before designing

At the start of a design task, ask the user these questions unless they have already answered them in the current conversation or project instructions:

1. **What accent color should the site use?** Default: a monochrome accent based on the primary text color.
2. **Which theme should the site support?** Options: dark, light, or both. Default: both.

Apply the answers consistently through design tokens. If the user accepts the defaults or does not specify a preference, use a monochrome accent and support both light and dark themes.

## Design goals

- Make the page feel modern, friendly, and crafted, with a clear product identity.
- Use generous spacing and rounded surfaces to keep dense information approachable.
- Let typography and product imagery carry the story. Avoid decorative elements without a purpose.
- Keep the organization’s homepage calm and navigable; let product pages be more visual and demonstrative.
- Make the next step obvious: explore, learn, download, or get support.

## Visual language

### Color and theme

- Use a restrained neutral canvas and surfaces. For light theme, use warm or cool off-white; for dark theme, use charcoal or deep neutral tones.
- Use the user's chosen accent consistently for primary actions, active states, and small emphasis moments. With the default monochrome accent, derive it from the primary text color and use opacity or tonal steps to distinguish states.
- Use near-black or deep neutral text in light theme and near-white text in dark theme; use muted neutral tones for supporting text.
- Separate sections with subtle tonal shifts, borders, or soft shadows instead of heavy rules.
- Keep contrast strong enough for small text and controls. Do not use pale text on pale surfaces.
- Define colors as tokens so themes and responsive states remain consistent.
- Support both light and dark themes by default. Use semantic tokens for page, surface, text, muted text, border, accent, and focus states.
- In dark theme, preserve clear separation between page and raised surfaces without relying on bright outlines everywhere.

Example tokens for a light theme (adapt as needed and define corresponding dark theme values):

```css
:root {
  --page: #f5f5f5;
  --surface: #ffffff;
  --surface-raised: #ffffff;
  --ink: #11182a;
  --muted: #626262;
  --accent: #202020;
  --line: rgb(0 0 0 / 12%);
  --radius-card: 1rem;
  --radius-control: 0.65rem;
}
```

### Typography

- Use a friendly geometric sans serif for headings and body copy. Poppins-like proportions are a good reference; choose an available, legible alternative when needed.
- Use a compact mono or technical face only for small labels, versions, metrics, or code-oriented details.
- Give headings a clear scale and confident weight. Keep body copy comfortably readable and limit line length.
- Use sentence case for most headings and labels. Avoid excessive all-caps styling.
- Keep hero headings short enough to scan. Break a long statement into deliberate lines instead of shrinking it excessively.

### Shape, depth, and motion

- Prefer rounded buttons, cards, media frames, and menus with consistent corner radii.
- Use a soft shadow or fine translucent border to lift controls from the page. Depth should be subtle, not glassy everywhere.
- Use short transitions for hover, focus, and active states. Avoid motion that delays reading or makes controls feel unstable.
- If a carousel or ticker moves automatically, keep the motion slow, pause it on hover/focus, and support reduced-motion preferences.

## Layout recipes

### Organization homepage

1. **Header:** Place the logo at the left and a compact set of primary links at the right. Group related products in a dropdown or menu. Make the menu usable by keyboard and touch.
2. **Hero:** Center a concise organization statement and one supporting paragraph in a constrained width. Use one or two clear actions, not a row of competing buttons.
3. **Featured product:** Use a two-column section with copy and actions on one side and a large product screenshot or illustration on the other. Stack these cleanly on narrow screens.
4. **Identity and values:** Present who the team serves and what it commits to in short, separate content blocks. Use generous whitespace rather than elaborate card grids.
5. **Proof points:** Show a small number of meaningful metrics or principles in a simple, balanced row. Explain what each figure represents.
6. **Footer:** Organize links into clear groups, include social links, and keep legal and affiliation details legible.

### Product landing page

1. **Product hero:** Center the product promise, one short explanation, and a prominent product visual. Put the primary action first, with support and source links nearby.
2. **Alternate paths:** If installation differs by platform or workflow, explain those paths under the main action in a compact line or secondary panel.
3. **Feature showcase:** Pair a large screenshot or demo with a small tab, button, or carousel control for each feature. Update the image, title, and explanation together.
4. **Capability catalog:** Show bundled integrations, extensions, or supported tools as an orderly grid or gently moving row. Keep labels readable and avoid making the whole section a wall of logos.
5. **Evidence:** Use benchmarks, testimonials, or compatibility details only when they are real and contextualized. Explain the setup behind comparisons.
6. **Supporting benefits:** Use alternating image-and-copy sections for launcher, customization, community, or workflow benefits. Keep each section focused on one message.
7. **Trust and final action:** Close with a concise transparency or open-source statement and repeat the primary action.

## Components and interaction

- **Buttons:** Use a strong filled accent style for the primary action and quieter outlined or translucent styles for secondary actions. Include visible hover, pressed, disabled, and keyboard-focus states.
- **Navigation menus:** Show a clear active state. Menus should open on click or keyboard, close predictably, and not depend on hover alone.
- **Feature tabs:** Make the selected item unmistakable. Support arrow-key navigation where appropriate and expose selected state to assistive technology.
- **Carousels:** Provide labeled next/previous controls or selectable tabs. Do not hide essential copy inside an inaccessible animation.
- **Cards and tiles:** Use consistent padding, corner radius, and alignment. Keep clickable areas obvious and avoid nested interactive elements.
- **Images:** Use real product screenshots when available, with deliberate crops and enough resolution. Give meaningful alt text; mark purely decorative imagery as decorative.

## Responsive behavior

- Build around a centered content container with a readable maximum width. Use fluid side gutters rather than fixed page margins.
- At narrow widths, stack columns, preserve the order of heading → explanation → action → visual, and let buttons wrap or fill available width.
- Collapse desktop navigation into a clear mobile menu. Ensure dropdowns and tabs remain touch-friendly.
- Scale hero text with a fluid range, but cap it so it does not overwhelm small screens.
- Prevent screenshots, metrics, and logo rows from causing horizontal page overflow. A carousel may scroll within its own region.
- Check the page at a small phone width, tablet width, and desktop width.

## Content and implementation guidance

- Write original copy for the current product. Borrow the structure and visual principles, never another site’s text or distinctive assets.
- Keep one primary message per section. Use short paragraphs and specific labels.
- Do not invent metrics, benchmarks, compatibility claims, testimonials, or supported integrations.
- Use semantic headings in order, descriptive link text, accessible labels, and visible focus indicators.
- Respect `prefers-reduced-motion`, keyboard interaction, and sufficient color contrast.
- Reuse spacing, color, type, and radius tokens rather than styling each section independently.
- Prefer a few strong visual moments over a stack of identical cards. Give each section a clear rhythm and purpose.

## Review checklist

- [ ] The page’s purpose is obvious within the first screen.
- [ ] The primary action is easy to find and visually distinct.
- [ ] Typography has a clear hierarchy and readable line lengths.
- [ ] Spacing, radii, colors, and button styles are consistent.
- [ ] Product imagery is crisp, relevant, and not stretched.
- [ ] Interactive controls work with keyboard and touch.
- [ ] Motion is subtle and can be reduced or paused.
- [ ] The layout works without horizontal overflow on mobile.
- [ ] Claims and metrics are accurate and clearly explained.
- [ ] The page feels like one coherent design system, not a set of unrelated sections.
