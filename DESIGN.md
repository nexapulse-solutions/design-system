# NexaPulse Design System — specification

Version 1.0 · 2026-12-05 · applies to articles, reports and internal documents.

The system answers one question: how does dense technical content stay readable for twenty
minutes on a dark screen? Everything below is a consequence of that, and every value is in
`css/np-design-system.css`.

## 1. Colour

| Token | Value | Role |
|---|---|---|
| `--np-canvas` | `#05090F` | page background |
| `--np-surface` | `#0B1220` | cards, table bodies |
| `--np-surface-raised` | `#101B2D` | raised panels, code blocks |
| `--np-text` | `#E6EDF6` | body and headings |
| `--np-text-muted` | `#A9B7C9` | secondary prose, captions |
| `--np-text-faint` | `#7A8798` | metadata, disabled |
| `--np-accent` | `#2DD4BF` | links, active state, one accent per viewport |
| `--np-accent-strong` | `#0D9488` | fills, borders where text is not on top |
| `--np-border` | `rgba(255,255,255,.09)` | separators |
| `--np-info` / `--np-danger` | `#93C5FD` / `#F87171` | semantic states, never decorative |

Measured WCAG contrast: text/canvas **16.9:1**, muted/canvas **9.8:1**, faint/canvas **5.5:1**,
accent/canvas **10.7:1**, inverse-on-accent **9.1:1**. White on `--np-accent-strong` is 3.74:1:
fine for borders and large type, **not** for body text — which is why in-content buttons use
`--np-text-inverse` on `--np-accent`, not white on the strong teal.

## 2. Type

| Step | Token | Size | Family / weight | Use |
|---|---|---|---|---|
| Display | `--np-text-display` | clamp(36 → 56px) | Inter 600 | landing and report covers |
| H1 | `--np-text-h1` | clamp(32 → 40px) | Inter 600 | article title |
| H2 | `--np-text-h2` | clamp(26 → 30px) | Inter 600 | sections |
| H3 | `--np-text-h3` | clamp(20 → 22px) | Inter 600 | sub-sections |
| Body | `--np-text-body` | 18px / 1.65 | Karla 400 | prose |
| Small | `--np-text-sm` | 16px / 1.55 | Karla 400 | captions, table cells |
| Label | `--np-text-label` | 12px / 1.2, `.08em` tracking | Inter 600 uppercase | table headers, eyebrows |

Headings get `letter-spacing: -0.02em` and `text-wrap: balance`. Body measure is **68ch**
(≈ 81 characters at 18px): past that, the eye loses the return to the next line.

## 3. Spacing and radius

`4 · 8 · 16 · 24 · 32 · 48 · 64px` (`--np-space-xs` … `--np-space-3xl`). Radius: `6px` inputs and
buttons, `10px` callouts, `14px` cards, `999px` only for chrome pills — never for in-content
buttons, which read as decoration rather than action.

## 4. Components

**Button (in content).** `.wp-block-button__link`, radius 6px, `--np-accent` background,
`--np-text-inverse` label, Inter 14/600, `8px 16px` padding. No shadow, no gradient.

**Table.** `div.np-ai-wrap > table.np-ai-table`. `th` is a 12px uppercase Inter label on
`--np-accent-wash` with a translucent bottom border; `td` is Karla 15/400 with a hairline
separator between rows; cells 12–14px padding. With four or more columns add `np-stack` and
`data-label` on each cell: below 700px rows become labelled cards instead of scrolling.

**Callout.** 10px radius, left 3px accent border, `--np-surface-raised` background.

**Code.** 14px Fira Code on `--np-surface-raised`, 10px radius, horizontal scroll inside the
block. Inline `<code>` wraps (`overflow-wrap: anywhere`): one long command must never widen
the page.

## 5. Rules that came from bugs, not taste

- An inline `<code>` with a long token widened the mobile viewport from 390px to 570px and put
  the whole article into horizontal scroll. Code wraps; blocks scroll.
- A wrapper with `overflow-x: auto` plus a mobile rule with `overflow: visible` produced a table
  that was both cut off and unscrollable. The wrapper scrolls **only** when the table is not
  stacked.
- `min-width: 540px` is reserved for tables of four or more columns; three-column tables shrink.
- The article title lives outside the content container in most WordPress themes. Styling
  `.entry-content h1` alone leaves it in the theme font while every subtitle is Inter.

## 6. Applying it to a new surface

1. Load the layer after the theme CSS.
2. Never restyle the site chrome through it: navigation, hero and footer have their own system.
3. If a value is missing, add a token first and use it in the same commit — no hard-coded hex.
4. Check three widths before calling it done: 390, 768, 1280px. `document.documentElement.scrollWidth`
   must equal `window.innerWidth` at all three.
