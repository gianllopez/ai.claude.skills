---
title: Choose One Elevation Style per Brand
impact: CRITICAL
description: Each brand chooses with the user how surfaces separate (borders, shadows or both) and applies that one style to every surface; the reference uses borders and no shadows
tags: surfaces, borders, shadows, elevation
---

## Choose One Elevation Style per Brand

**Impact (CRITICAL):** Borders on some surfaces and shadows on others make the system look improvised; one elevation style, chosen once, keeps every surface related.

**Guidelines:**

1. Choose the elevation style with the user from alternatives: borders, shadows or a defined mix (reference: _ASKIT_ uses no `box-shadow`, `drop-shadow`, `text-shadow`, inset shadow or _Tailwind CSS_ `ring-*` utility, and a 1px border on every card, menu, modal, table, tooltip and toast)
2. Apply the chosen style to every surface that needs separation, never one style per component; wherever it uses borders, their tones follow `surf-tinted-border-200` and `surf-neutral-borders`, and form controls keep their border in any style
3. Shadows do not reproduce in print: printed pieces separate surfaces with borders or fills
4. Modals and side panels sit on a backdrop of `secondary-950` at 50 % opacity
5. The logo never gets shadows or effects

**Incorrect (borders on one surface, shadows on another):**

```css
.menu {
  box-shadow: 0 8px 24px rgba(0, 0, 0, 0.12);
}
.modal {
  border: 1px solid var(--neutral-200);
}
```

**Correct (_ASKIT_ reference: one style, borders only):**

```css
.menu {
  border: 1px solid var(--neutral-200);
}
```

Reference: [ASKIT design system](https://claude.ai/artifact/9eCaJesYHHVPdcU3Unoq1W)
