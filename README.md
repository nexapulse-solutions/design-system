# NexaPulse Design System

Design tokens and the CSS layer we use for long-form reading surfaces: articles, reports,
technical notes. Built for a dark, low-chrome interface with one accent colour, because the
content is dense and the reading experience is the product.

- `DESIGN.md` — the specification: tokens, type scale, spacing, components, rules.
- `css/np-design-system.css` — the layer itself, ~12 KB, no build step, no dependencies.
- `tokens/` — the same tokens exported as DTCG JSON, CSS custom properties and a Tailwind preset.

## Use it

```html
<link rel="stylesheet" href="css/np-design-system.css">
```

Component rules are scoped to `.entry-content` and `.np-*` classes, so the layer does not
touch site chrome (navigation, hero, footer). Tokens are in `:root` and can be overridden
per project:

```css
:root { --np-accent: #22C55E; --np-measure: 72ch; }
```

## Principles

1. **One accent per viewport.** Teal marks what is interactive or decided; nothing else competes.
2. **Body text is 18px at 1.65, capped at 68ch.** Wider columns read worse, not better.
3. **Two families only.** Inter for display and labels, Karla for reading, Fira Code for code.
4. **Contrast is measured, not assumed.** Text on canvas is 16.9:1, muted 9.8:1, faint 5.5:1.
5. **Tables scroll, pages never do.** A table wider than its container scrolls inside its wrapper;
   the document itself must never gain a horizontal scrollbar.

## What this is not

It is not a component library: there is no JavaScript, no framework, no icon set. It is the
typographic and colour contract we keep across WordPress, PDF reports and internal docs.

## License

MIT for the code and the token files. The NexaPulse name and logo are trademarks of
NexaPulse Solutions s.r.o. and are not covered by the licence.

Maintained by [NexaPulse Solutions s.r.o.](https://nexapulse.eu) — Prague.
