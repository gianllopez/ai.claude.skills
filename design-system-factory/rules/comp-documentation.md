---
title: Document Every Component With the Same Sections
impact: HIGH
description: Each component has a Spanish documentation file (description, classes, measures or composition, Tailwind CSS equivalent when it applies, rules) and a preview with no text that explains its use
tags: components, documentation, readme, preview
---

## Document Every Component With the Same Sections

**Impact (HIGH):** Irregular component docs hide classes and rules; a fixed shape lets people and agents find the same information in every file.

**Guidelines:**

1. First line after the title: one-sentence purpose
2. **Clases**: every class of the block written in full (no `--error` shorthand), including helper elements and modifiers
3. **Medidas or Composición**: sizes, tones and layout; "Tipografía", "Impresión" and "Archivo de imprenta" for print pieces
4. **Equivalente en _Tailwind CSS_**: for every component in the "Marca" group and the interface groups of `comp-catalog` ("Acciones" to "Retroalimentación"), so projects with _Tailwind CSS_ can build them without `bundle.css`; not for "Comunicación"
5. **Reglas**: short imperative bullets, including every explanation of when and how to use the component
6. A preview that renders every variant and state, using only bundle classes, sample data in Spanish and a height that keeps open menus, tooltips and modals from being cropped
7. The preview carries no text that explains the component's use (notes, captions, "usar para…" labels); that explanation goes in "Reglas", and the only text in the preview is the component's own sample content

**Incorrect (incomplete file, use explained in the preview):**

```md
# badge

Etiqueta. Clases: `badge` + variante (`--error`, `--info`).
```

```html
<!-- components/badge/preview.html -->
<span class="badge badge--success">Pagada</span>
<p>Úsalo solo para estados; no es un botón.</p>
```

**Correct (full shape, use explained in Reglas):**

```md
# badge

Etiqueta corta en forma de píldora para estados, categorías o novedades.

**Clases**: `badge`, `badge--success`, `badge--error`, `badge--warning`, `badge--info`; ícono opcional `badge__icon` (16px).

**Medidas**

| Variante                                                          | Uso     | Fondo / texto / borde                                 |
| ----------------------------------------------------------------- | ------- | ----------------------------------------------------- |
| `badge--success`, `badge--error`, `badge--warning`, `badge--info` | estados | `<status>-50` / `<status>-950` / borde `<status>-200` |

**Equivalente en _Tailwind CSS_**: `inline-flex items-center gap-1 rounded-full border px-3 py-1 text-xs font-medium`.

**Reglas**

- Una o dos palabras. No es un botón: no lleva acción.
```

```html
<!-- components/badge/preview.html -->
<span class="badge badge--success">Pagada</span>
<span class="badge badge--error">Vencida</span>
<span class="badge badge--warning">Pendiente</span>
<span class="badge badge--info">Nueva</span>
```

Reference: [ASKIT design system](https://claude.ai/artifact/9eCaJesYHHVPdcU3Unoq1W)
