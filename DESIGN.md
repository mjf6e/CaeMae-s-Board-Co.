# CaeMae's Board Co. design system

Direction: warm sand and deep navy, with fig for every action. It should feel like a good dockside restaurant menu, not a template. The photos are warm food, so the page around them is warm too. Based on the existing brand (CM monogram, fig, navy) and judgment, not on a comparison of other sites.

## Color

| Token | Value | Role |
|---|---|---|
| `--sand` | #faf5ec | Page background |
| `--paper` | #fffdf8 | Raised surfaces: form, home panel |
| `--line` | #e3d8c6 | Borders and rules |
| `--ink` | #14304a | Body text, headings, the water panel, footer |
| `--ink-soft` | #4a5f73 | Secondary text (6.1:1 on sand) |
| `--fig` | #7a2e4f | Primary actions and big numerals (9.0:1 with white text) |
| `--fig-dark` | #5f2240 | Primary hover |
| `--teal` | #1f6f78 | Small labels, focus ring (5.4:1 on sand) |
| `--sun` | #f2b84b | Accent on dark surfaces and underline marks only |
| `--ink-muted` | #c9d6e2 | Secondary text on navy (9.2:1) |

Rules: one action color (fig). Sun is never text on a light background. No gradients.

## Typography

- Display: Gloock, headings only, weight 400.
- Body: Hanken Grotesk 400, 500, 700.
- Scale: 14, 15, 17 (body), 20, 24, clamp(30 to 42), clamp(40 to 70).
- Body line height 1.6, headings 1.08 to 1.15. Paragraphs max 62ch.

## Spacing and shape

- 8px base: 8, 16, 24, 32, 48, 72, 112.
- Section padding: clamp(64px, 9vw, 112px). Content width 1200px.
- Radius: 6px inputs, 10px photos and panels, 8px buttons. The hero photo is an arch (fully rounded top, 10px bottom).
- Shadow: one soft shadow, hero photo only.

## Components

- Primary button: fig, white text, 8px radius, 48px tall. Hover fig-dark. On navy: sun background, navy text.
- Quiet link: bold, 2px sun underline, 5px offset.
- Inputs: white on paper, 2px line border, ink border on focus, 6px radius.
- Focus: 3px teal outline, sun on navy.
- Facts row and sizes table: hairline rules, no cards.

## Logo

A thin ring around the CM monogram (Gloock), with the name in navy above it and a hairline rule on each side. Plum on light backgrounds, gold on navy. Files are in `images/`: `logo-lockup` (name and ring), `logo-mark` (ring alone, heavier strokes for small sizes), reversed versions for dark backgrounds, and `app-icon`, `icon-192`, `icon-512`, `apple-touch-icon` and `favicon.svg` for tabs and phone bookmarks. Keep clear space around the ring equal to its inner circle's radius.

## Imagery

Real food photos only. Hero is the Round Table in an arch crop. Photos have 10px radius, no overlays or filters. Stock photos until Caeleigh's own boards replace them. A boat or deck photo is still missing and is the top image to add.
