---
title: Set the Slogan in Its Fixed Form
impact: HIGH
description: The slogan keeps its exact wording; its composed form is designed for each brand from alternatives and fixed in the `slogan` component, and everywhere else it is plain text
tags: brand, slogan, typography
---

## Set the Slogan in Its Fixed Form

**Impact (HIGH):** Slogans rewritten per piece ("Innovación local e impacto global.") stop being a brand asset, and a composed form copied from another brand makes two systems look like one.

**Guidelines:**

1. Wording: the slogan keeps its exact wording, punctuation included, in every form; it is never rephrased or shortened
2. Two forms: the composed form where the slogan stands as a graphic element of the piece (the scaled slogan of `brand-graphic-devices`, stationery footers), and the plain-text form, at the size of the surrounding text, everywhere else (footer, email signature, business card back, the system's `Cover`)
3. The composed form is designed from scratch for each brand: propose distinct alternatives (see `scope-alternatives-first`) and implement the one the user chooses; the reference construction is one brand's result, never a default or a starting point
4. Record the chosen construction in the `slogan` component file (lines, sizes, weights, tones and any accent), with its sizes as custom properties and a negative variant for dark backgrounds
5. Tones come from the palette with measured contrast (see `color-measure-contrast`), and in print no part of the slogan goes below 9pt (see `print-minimum-sizes`)

**Incorrect (rewritten slogan and added punctuation, and another brand's construction copied without alternatives):**

```html
<p class="footer__slogan">Innovación local, impacto global.</p>
<p style="font-size:18px">Innovación local e impacto global</p>
```

```text
New brand, slogan "Sabor que se comparte": set straight away as a small lead line "Sabor que"
and a 2.5× main line "se comparte" closed by a primary-500 square, the ASKIT construction,
with no alternatives shown
```

**Correct (each brand's own form, chosen from alternatives and recorded in its component):**

```text
Alternatives for the composed form: A · Palabra resaltada, B · Dos líneas con acento,
C · Bloque en mayúsculas → the user chooses A → construction recorded in components/slogan/README.md
```

```html
<!-- ASKIT's chosen form: one brand's result, not a template -->
<p class="slogan letter__slogan">
  <span class="slogan__lead">Innovación local,</span>
  <span class="slogan__main"
    >impacto global<span class="slogan__dot"></span
  ></span>
</p>
<p class="footer__slogan">Innovación local, impacto global</p>
```

Reference: [ASKIT design system](https://claude.ai/artifact/9eCaJesYHHVPdcU3Unoq1W)
