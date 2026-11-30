# Risk Register Builder

[![License](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](LICENSE)
[![Next.js](https://img.shields.io/badge/Next.js-16-black.svg)](https://nextjs.org)
[![TypeScript](https://img.shields.io/badge/TypeScript-strict-3178c6.svg)](https://www.typescriptlang.org)

**[risk-register-builder.vercel.app](https://risk-register-builder.vercel.app)** — build a scored, bilingual risk register in the browser, then export it to Excel, PDF, PowerPoint or PNG. Nothing you type leaves your machine.

A risk register is a document, so the tool treats it like one: you add threats, score them on a 1–5 ordinal screen, watch them land on a 5×5 matrix, and export a register you can hand to a client. Built for the TVRA (Threat, Vulnerability, Risk Assessment) method taught on the HKIOS ESM-L4 course, and usable for any qualitative risk assessment.

## The 30-second version

1. Open the **[live app](https://risk-register-builder.vercel.app)**.
2. Pick threats from the presets, or add your own.
3. Score probability, three impact axes, and two control axes.
4. Export.

No account, no backend, no tracking. Your register is held in `localStorage` on your own device. A share link encodes the register into the URL query string — see [Privacy](#privacy) for what that implies.

## How the scoring works

Two formulas, both using 1–5 inputs:

```
Inherent threat = (life + assets + business) × probability
Residual risk   = inherent threat × (control sum − 2) / 8
```

Where **control sum** = internal + external resources, scored **1 = strong, 5 = weak**. The `(sum − 2) / 8` term is the fraction of inherent risk that survives the controls: `0` when controls absorb everything, `1` when they do nothing.

Banding is on the residual score: **low 0–15, medium 16–40, high 41–75**.

This is an ordinal screen for prioritising and communicating, not a quantitative loss estimate. Every arithmetic step lives in [`src/lib/calculations.ts`](src/lib/calculations.ts) so the UI and the exports can't drift apart.

`★ Insight ─────────────────────────────────────`
The `(controlSum − 2) / 8` divisor is what makes the extremes behave. With both controls "strong" (1+1), the factor is `0` — controls nullify the threat. With both "weak" (5+5), it's `1` — residual equals inherent. Had the formula been `sum / 10`, the best case would still leave 20% of the risk standing, and no register could ever record "we have addressed this."
`─────────────────────────────────────────────────`

## What's in it

| | |
|---|---|
| **Two modes** | Wizard (guided, four steps) for a first register; Expert (single page) for people who know what they're doing |
| **Taxonomy** | Four orthogonal axes, each from a published standard — see [`docs/taxonomy.md`](docs/taxonomy.md) |
| **Risk matrix** | Interactive 5×5 heatmap, threats plotted as markers, click a zone to filter |
| **Exports** | Excel (editable, full data), PDF, PowerPoint, PNG — all bilingual |
| **Language** | 繁體中文 / English throughout, including exports |
| **Teaching layer** | An in-app reference explaining the method, its sources and its limits |

### The taxonomy

Every threat is classified on four axes, each taken from a standard rather than invented here:

| Axis | Source | Values |
|---|---|---|
| Category | ISO/IEC 27005 threat types, widened | 10 domains + `custom` |
| Threat source | NIST SP 800-30 Rev. 1, Table D-2 | Adversarial, Accidental, Structural, Environmental |
| People / Process / Technology | the classic PPT triad | multi-valued |
| STRIDE | Microsoft (Garg & Kohnfelder) | S, T, R, I, D, E — information-system threats only |

Reasoning for each choice, including what was deliberately widened and why, is in [`docs/taxonomy.md`](docs/taxonomy.md).

## Run it locally

```bash
npm install
npm run dev          # http://localhost:3000
```

```bash
npm run build        # production build
npx tsc --noEmit     # typecheck
npx vitest run       # unit tests   (92 tests)
npx playwright test  # end-to-end   (needs a browser)
```

Stack: Next.js 16 (App Router), React 19, TypeScript, Zustand, Tailwind CSS 4, shadcn/ui. Exports use `exceljs`, `@react-pdf/renderer` and `pptxgenjs`.

## Privacy

There is no backend. The app makes no API calls, sets no cookies, and runs no analytics; registers are held in `localStorage` on your own device.

A share link encodes the whole register into the URL. Note what that means: the payload sits in the **query string** (`?data=…`), not the fragment. Opening a share link therefore sends it to the web server that hosts the page — where it can appear in that server's access logs — and it will also appear in browser history and in any chat client you paste it into.

So: the app never transmits your register, but a share link does, on whichever hop it travels. Treat one with the same care as the register itself, and prefer exporting a file when the contents are sensitive.

## Licence

The source code is **Apache-2.0** — see [`LICENSE`](LICENSE).

The in-app teaching text (`src/lib/education.ts`, and the `education*` strings in `src/lib/i18n.ts`) is **not** covered by that licence: © 2026 Albert Hui, all rights reserved. Full scope, plus the position on cited standards, is set out in [`NOTICE`](NOTICE).

## Credits

Built by [Albert Hui](https://www.securityronin.com/) at [Security Ronin](https://www.securityronin.com/), for the HKIOS ESM-L4 course. The HKIOS and Security Ronin marks belong to their respective owners; this repository contains no courseware.
