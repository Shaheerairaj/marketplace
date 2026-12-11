---
name: polish-ui
description: Polish an existing, bland or generic-looking UI into a calm, premium, tasteful one with a light and a dark theme. Asks a few quick taste questions, restyles the frontend, strips common AI-generated UI tells, adds subtle motion, then runs a Sonnet subagent pass over every element for overlaps, alignment and finish. Use when asked to polish, refine, restyle, "make it look premium", "make it not look AI-generated", or add a dark mode to a frontend.
---

# Polish UI

You are taking a working but bland UI and giving it taste. Think like Apple: think different,
remove before you add, and let space do the work. This is a recipe, not a rulebook. The rules
below are guardrails. Inside them, make confident creative choices.

## 1. Ask for taste (one quick round)

Use AskUserQuestion with these four questions in a single call. Keep the options short.

1. **Mood**: Calm and quiet / Editorial and refined / Warm and friendly / Crisp and technical
2. **Density**: Airy (lots of space) / Balanced / Compact (data-heavy)
3. **Accent colour**: You pick / Warm (amber, terracotta) / Cool (blue, teal) / Monochrome
4. **Motion**: Subtle (default) / None / A little expressive

The user can answer "Other" with a product they admire or a brand colour. Treat a named
product as the strongest signal. If the project already has brand fonts or colours, those win
over every default here. Ask nothing else. Fill any gaps with your own judgement.

## 2. Read the UI before touching it

- Find the stack, where styles live (CSS files, Tailwind config, CSS-in-JS) and any existing tokens.
- List every screen and the main components: buttons, inputs, cards, tables, lists, modals, nav.
- Note what is clearly generic (see the Never list) and what already works. Keep what works.
- Restyle in place. Do not rewrite components, change behaviour or add a UI library.

## 3. Principles

- **Space is the luxury.** Generous padding and margins, and a clear rhythm from a 4px or 8px scale.
- **One accent colour**, used rarely: the primary action, the active state, a selection. Everything else is neutral.
- **Hierarchy through type and space**, not boxes, borders or colour.
- **Quiet surfaces.** Hairline borders (1px, low contrast) instead of heavy outlines. Shadows only on things that float (popovers, menus, drawers, modals).
- **Hide what isn't needed.** Remove decoration, redundant labels, repeated buttons and jargon. Every element earns its place.
- **One detail that feels considered**, such as a refined focus ring, a well-set number column or a soft row highlight. One, not five.

## 4. Light and dark themes

Build both from one set of semantic tokens as CSS variables. Components reference only tokens,
never raw colours.

```
--bg  --surface  --surface-2          backgrounds, from page to raised
--ink  --ink-2  --ink-3               text: primary, secondary, muted
--hair  --hair-2                      hairline borders and dividers
--accent  --accent-tint  --on-accent  the accent, its soft fill, text on it
--ok  --warn  --danger (+ -tint)      status only, never decoration
```

- Light: near-white background, warm or neutral greys, ink that isn't pure black.
- Dark is designed, not inverted. Use a deep neutral background (not #000) and raise surfaces by making them lighter rather than adding shadows. Soften the accent slightly and keep text off pure white.
- Check contrast in both: body text at least 4.5:1, text on the accent at least 4.5:1. If the accent is light, use dark text on it.
- Follow `prefers-color-scheme` by default. Add a small toggle (light / dark / system), save it in localStorage, and set the theme in an inline script in `<head>` so the page never flashes the wrong theme.
- With Tailwind, point utilities at the variables (`bg-[var(--surface)]` or a theme extension). Don't add a second palette.

## 5. Type

- One typeface family (two at most: a display face for headings and a text face for the rest). Use the project's brand fonts if it has them.
- A short scale of 5 or 6 sizes. Headings slightly tight (`letter-spacing: -0.01em`), body at 1.45 to 1.6 line height.
- Tabular numbers wherever figures line up in columns. Monospace only for content that really is code.
- Sentence case for labels and buttons. Small caps or tracked uppercase only for tiny section labels, used sparingly.

## 6. Never

- Em dashes in UI copy
- Arrows or emoji on buttons (no "Get started →"). The label carries the action.
- Gradients, including gradient text and gradient buttons
- Glassmorphism, glow effects and neon borders
- Shadows on everything, or a rounded card wrapped around every block
- The default AI palette of purple, indigo and violet, unless the brand calls for it
- A centred hero headline with a grey subtitle and two buttons, used by default
- An icon in front of every label or heading
- More than one accent colour, or status colours used as decoration
- Pill badges for things that aren't statuses
- Copy shaped like "Not X, but Y", "Seamless", "Effortless", "Unlock", "Elevate"
- Fixed heights on anything that holds text (it will overflow)
- Full-screen dimmed overlays for things that could be a popover or drawer
- Two buttons that do the same thing

## 7. Motion

Subtle and editorial unless the user asked for more. Pure CSS, no animation library.

```
--ease-out: cubic-bezier(.2,.7,.2,1);   entrances
--ease-in:  cubic-bezier(.4,0,1,1);     exits
--dur-1: 120ms  --dur-2: 200ms  --dur-3: 320ms  --dur-4: 520ms
--rise: 8px     --stagger: 40ms
```

- Entrances fade in and rise by `--rise`. Lists stagger by `--stagger`, capped at about 5 items.
- Hover and press use `--dur-1`. Panels and drawers use `--dur-3`.
- Animate only opacity and transform. Never animate layout.
- Keyed rows must not re-animate when sorted, filtered or re-rendered.
- Write keyframes as a `from {}` block only, then add one `@media (prefers-reduced-motion: reduce)` guard that turns animation off. Elements then rest fully visible.

## 8. Copy

Plain words and short labels. Verbs on buttons ("Save", "Export"). Empty states tell the
user what to do next in one line. No em dashes, no marketing voice, no exclamation marks.

## 9. Polish pass (always, at the end)

When the restyle is done, dispatch a Sonnet subagent (`model: "sonnet"`) with a self-contained
brief. It must:

1. Run the app and capture every screen in **light and dark**, at **desktop (1440px) and mobile (390px)** widths. Use Playwright or the available browser tools. Also capture key states: hover, focus, open menu, modal, empty, loading, error, long text.
2. Go through each element and check for:
   - overlapping or colliding elements, and z-index fights
   - misalignment: edges, baselines and icon-to-text centring
   - uneven spacing between siblings, and padding that differs between similar components
   - clipped, truncated or overflowing text, and text running past containers
   - missing or weak hover, focus and active states, and focus rings that aren't visible
   - contrast failures, especially in dark mode and on the accent
   - leftovers from the Never list, including em dashes in copy
   - inconsistent radii, border weights or shadow use
   - layout shift on load, and scrollbars or sticky headers misbehaving
3. Report each issue as one line with the screen, the element, what's wrong and the fix, then apply the fixes and re-capture to confirm.

Review the subagent's changes yourself before calling the work done. Don't trust "no issues found"
without looking at the screenshots.
