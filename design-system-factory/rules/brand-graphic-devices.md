---
title: Design Graphic Devices per Brand, One per Piece
impact: HIGH
description: Each brand's graphic devices are chosen with the user from alternatives, documented in their own component files, never sit behind text, and only one is used per piece
tags: brand, graphics, pattern, progression, slogan
---

## Design Graphic Devices per Brand, One per Piece

**Impact (HIGH):** Stacking devices turns pieces into collages, and devices copied from another brand make two systems look like one.

**Guidelines:**

1. Each brand gets its own devices, chosen with the user from alternatives (see `scope-alternatives-first`): derived from the logo, taken from material the brand already uses, or created for it; another brand's devices are never a default (reference: _ASKIT_ derives them from the square dot of the "i" and "Innovación local, impacto global")
2. Pattern (reference: _ASKIT_): 16px `primary-500` squares every 48px, in corners or bands, on `white` or `secondary-800`
3. Progression (reference: _ASKIT_): seven `primary-500` squares, each 1.5× the previous, gap 0.7× its own side, bottom-aligned, the last one cut by the edge; unit set by `--progression-unit`
4. Scaled slogan (reference: _ASKIT_): the slogan set large as the main graphic of the piece, in the form of `brand-slogan-form`; the slogan at text size (footer, signature, card back) is copy, not a device
5. One device per piece; never combined with another device; never on photographs or on a background of its own tone; its corner style is recorded in its component file (see `found-spacing-radius`; reference: _ASKIT_ `radius-none`)
6. Never place text over a device; text and device occupy separate areas of the piece
7. Each device gets its own component file (reference: _ASKIT_ `pattern`, `progression`, `slogan`) even when few pieces use it, because derived designs need its exact construction

**Incorrect (two devices and text on the pattern):**

```html
<section class="post">
  <svg class="post__pattern">…</svg>
  <ol class="progression">
    …
  </ol>
  <h2 class="post__title" style="position:absolute;top:0">sobre el patrón</h2>
</section>
```

**Correct (_ASKIT_ reference: one device, clear of text):**

```html
<section class="businesscard businesscard--back">
  <p class="businesscard__slogan">Innovación local,<br />impacto global</p>
  <ol class="progression businesscard__progression" aria-hidden="true">
    <li class="progression__step"></li>
    … seven steps …
  </ol>
</section>
```

Reference: [ASKIT design system](https://claude.ai/artifact/9eCaJesYHHVPdcU3Unoq1W)
