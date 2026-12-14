---
title: Ship Only the Logo Variants in Use
impact: CRITICAL
description: The logo ships as a primary lockup and a symbol in only the color variants that catalog pieces use, with text outlined, plus the favicon, app icons and manifest when the brand has a website or app
tags: logo, brand, assets, favicon, app icon
---

## Ship Only the Logo Variants in Use

**Impact (CRITICAL):** A variant a piece needs but the system lacks pushes people to recolor or screenshot the logo, the most visible brand error; a variant no piece uses is one more file to keep, audit and get wrong.

**Guidelines:**

1. Two forms: `logo__primary--*` (full logo, default) and `logo__symbol--*` (symbol only: favicon, app icon, avatar, small marks)
2. Color modifiers name how each variant is colored, in English kebab-case, and are defined from the brand's own logo (reference: _ASKIT_ `--gradient` for light backgrounds and the default, `--gradient-negative` for dark backgrounds, primary only, `--flat` for solid brand colors, small sizes and print, `--negative` all white, `--black` one-ink print)
3. Ship a variant only when it is in use: a piece of the catalog (see `comp-catalog`) places it, or, for the favicon, the app icons and the `site.webmanifest`, the brand has a website or an app
4. When a piece starts needing a variant, generate it then from the original vectors; when no piece uses a variant anymore, remove it (see `gov-versioning`, `gov-assets-registry`)
5. Text converted to outlines; never retyped with the font
6. Derived files, each generated from the variant it comes from and shipped under the same condition: PNG for email (`--width_480` for the newsletter, symbol `--width_112` for the signature); for a website or app, SVG favicon = the symbol file, PNG favicon `--width_32`, app icons 180/192/512 light and 512 dark, and a `site.webmanifest`
7. The logo group file lists, next to each file, the pieces that use it, or the website or app
8. Remove duplicates (one SVG serving as both symbol and favicon is one file)

**Incorrect (every variant shipped, several with no piece using them):**

```text
logo__primary--gradient.svg            letter, folder, letterhead, post
logo__primary--gradient-negative.svg   (no piece)
logo__primary--flat.svg                (no piece)
logo__primary--black.svg               (no piece)
logo__symbol--negative.svg             (no piece)
logo__favicon--gradient--width_32.png  (the brand has no website or app)
```

**Correct (_ASKIT_ reference set, every file in use):**

```text
logo__primary--gradient.svg              letter, folder cover, letterhead, quote, invoice, post
logo__symbol--gradient.svg               folder back cover, report header; also the SVG favicon
logo__primary--gradient--width_480.png   newsletter
logo__symbol--gradient--width_112.png    signature
logo__favicon--gradient--width_32.png    askit.com.co
logo__app-icon--light--width_180.png     askit.com.co (also _192 and _512)
logo__app-icon--dark--width_512.png      askit.com.co
site.webmanifest                         askit.com.co
```

Reference: [ASKIT design system](https://claude.ai/artifact/9eCaJesYHHVPdcU3Unoq1W)
