# Honorare — Brand Guide v0.1

> **Status:** a foundational draft. Not yet validated against a real customer, physician users, or a professional design eye. Items marked `[PROVISIONAL]` need validation before being treated as final.

---

## 1. Positioning

### What Honorare is
Honorare is the **physician's running account with the operadora**. It calculates what each procedure should pay, reconciles that against what was actually paid, and identifies discrepancies worth disputing.

### What Honorare is **not**
- It is not an electronic medical record
- It is not a medical scheduler
- It is not clinic management
- It is not "healthcare" — it is **specialized finance for physicians**

That distinction governs every visual and copy decision. If an element (a color, an icon, an illustration, a word) pulls the brand toward "healthcare" instead of "finance", it is wrong.

### Who it is for
Direct customer: billing companies (firms that manage medical payment control).
End user: physicians, especially surgeons and anesthesiologists working with UNIMED.

### Mental category
Honorare sits closer to **Conta Azul, Stripe, Wise, Linear** than to **Doctoralia, iClinic, Memed, Tasy**. The vibe is specialized fintech / productivity product — not hospital software.

---

## 2. Brand attributes

Defined together with the project owner and fixed as a compass for decisions.

| Attribute | Means | Does not mean |
|---|---|---|
| **Modernity** | A contemporary, well-designed, up-to-date product | Trendy, purple gradients, 3D illustrations, "young tech" |
| **Relief** | "Someone is handling this for me", calm, quiet confidence | Cute, casual, a mascot, copy that is "too friendly" |
| **A direct, clear voice** | Speaks like a sensible person, with no jargon or frills | Robotically cold, legally formal, fintech slang |

**A tension to manage:** "modernity" + "relief" can become "calm modern" (Linear, Things, Stripe Atlas) or "energetic modern" (Notion, Figma). Honorare is **calm modern**. Always.

---

## 3. Voice and tone

> The copy examples below are the actual product strings and stay in Portuguese — the product's users are Brazilian physicians and billing operators.

### Copy principles

1. **Say what matters, then explain.** "Sua guia foi paga abaixo do esperado. Faltam R$ 340,00 — dá para contestar."
2. **Do not use design or tech jargon.** Say "valor pago", not "amount". Say "guia", not "claim".
3. **Do not use inflated financial jargon.** Say "diferença", not "divergência financeira material".
4. **Use plain Portuguese.** Short sentences. Commas instead of dramatic em dashes.
5. **Do not try to sound too human.** No emoji, no "Oi! 👋", no exclamation marks. A surgeon has no patience for it.
6. **Acknowledge the problem before offering the solution.** "Demonstrativo difícil de ler? Esse é o ponto." beats "Simplifique seu controle financeiro!".

### Side-by-side examples

| ❌ Avoid | ✅ Prefer |
|---|---|
| "Ops! Algo deu errado 😅" | "Não consegui salvar. Tenta de novo?" |
| "Identificamos uma possível glosa indevida" | "Essa guia foi paga R$ 340 a menos. Dá para contestar." |
| "Dashboard de Performance Financeira" | "Pagamentos do mês" |
| "Onboarding completo!" | "Pronto. Seus dados estão configurados." |
| "Suas guias estão sendo processadas..." | "Calculando." |
| "Bem-vindo ao Honorare!" | "Bom te ver." (or nothing — go straight to the screen) |

### Tone in specific situations

- **User error:** factual, no blame. *"O CPF tem 11 dígitos. Esse veio com 10."*
- **System error:** take responsibility. *"Não consegui carregar suas guias. Já tentamos de novo automaticamente."*
- **Good news (payment as expected):** understated. *"Conforme: R$ 1.580,00."* — no emoji, no "Parabéns!"
- **Bad news (a discrepancy):** direct and useful. *"Diferença de R$ 340. Provável: tabela de porte aplicada errada."*
- **Email/notification:** a descriptive, non-clickbait subject. *"3 divergências novas em guias de outubro"*, not *"Você precisa ver isso!"*

---

## 4. Color palette

> **[PROVISIONAL]** The hex values are a starting point. Validate them on real screens with real data before locking them in. Especially: contrast on mobile, legibility in low light, and how the palette behaves with dense tables of numbers.

### Principle
A warm off-white ("good cotton paper"), an almost-black brown ink, and sparing earthy accents. The green and red used for status belong to the same earthy family — they are not pure primaries.

### Colors

| Name | Hex | Use |
|---|---|---|
| Pergaminho | `#F6F1EA` | The main page background |
| Pergaminho claro | `#FBF7F1` | Cards, raised surfaces, modals |
| Tinta | `#1F1B16` | Main text. Never use `#000000` |
| Tinta secundária | `#6B6259` | Labels, metadata, supporting text |
| Tinta terciária | `#9A8F82` | Placeholders, disabled text |
| Borda discreta | `#E5DCCC` | Subtle divisions, separators |
| Borda média | `#CFC4B0` | Input and table borders |
| Terracota (the brand accent) | `#B8593A` | Logo, important links, the primary CTA. **Maximum restraint.** |
| Terracota escuro | `#8F4329` | Terracotta hover/active |
| Verde-musgo (positive) | `#5C7A4E` | "Conforme", "Pago" |
| Verde-musgo claro | `#E8EFE2` | Background of positive badges |
| Ferrugem (negative) | `#A14B3A` | "Divergência", "Glosa indevida" |
| Ferrugem claro | `#F4E4DD` | Background of negative badges |
| Âmbar (attention) | `#A8702C` | "Pendente", "Aguardando" |
| Âmbar claro | `#F2E9D6` | Background of attention badges |

### Usage rules

- **80% pergaminho + 15% inks + 5% accents.** If accents exceed 5% of the screen, it is wrong.
- **Terracotta does not go on a large background.** It is the color of the logo, links, the primary CTA, a highlighted icon. On a large surface it tires the eye and loses its sophistication.
- **Never pure green `#00FF00` or pure red `#FF0000`.** Status colors stay in the earthy family.
- **No gradients.** Anywhere. None.
- **No dark mode in the MVP.** Design well on pergaminho first.

---

## 5. Typography

### Principle
One well-crafted modern sans-serif, with no serif+sans pairing. Tabular numbers enabled anywhere a monetary value is shown.

### Typeface

**[PROVISIONAL — pick 1 of the 3 before implementing]**

#### Option A — Inter (recommended as a starting point)
- Free, Google Fonts, broad Latin coverage
- Excellent for interfaces, mature tabular numbers
- Risk: extremely common; the brand may look like "just another SaaS"

#### Option B — Geist
- Free, created by Vercel
- More contemporary, a light "current tech" feel
- Risk: also already popular, and designed for a dark theme (check it on pergaminho)

#### Option C — IBM Plex Sans
- Free, Google Fonts
- Has a character of its own, differentiates more
- Pairs well with IBM Plex Mono for the wordmark and numbers — a possible cohesive duo
- Risk: slightly heavier visual weight; validate on mobile

**Practical recommendation:** start with **IBM Plex Sans + IBM Plex Mono**. More distinctive, a type pair already designed to live together, and free.

### Hierarchy

| Level | Size | Weight | Use |
|---|---|---|---|
| Display | 32–40px | 600 | Main page title |
| H1 | 24–28px | 600 | Main section title |
| H2 | 20–22px | 600 | Secondary section title |
| H3 | 16–18px | 600 | Subtitle |
| Body | 15–16px | 400 | Base text |
| Small body | 13–14px | 400 | Secondary text |
| Label | 12–13px | 500 | Form labels, metadata |
| Mono (numbers) | 15–16px | 400 | Monetary values, IDs, TUSS codes |

### Rules

- **Monetary numbers always in mono or with `font-variant-numeric: tabular-nums`.** Non-negotiable.
- **Generous line-height.** 1.5 for body, 1.3 for headings.
- **Slightly negative letter-spacing on large headings** (-0.01 to -0.02em). Neutral in body text.
- **No uppercase in body text.** Caps only in very specific, short labels (e.g. "TUSS", "CRM").

---

## 6. Logo / Wordmark

### [PROVISIONAL] Direction

**A wordmark, no symbol.** Explicitly resist the temptation to create an abstract icon.

Main direction: `honorare` in **lowercase**, in IBM Plex Mono (or a similar good-quality monospace), in terracotta `#B8593A` or ink `#1F1B16` depending on the background.

Rationale:
- Lowercase conveys contemporaneity without aggression
- Monospace suggests precision, systems, code — it instantly sets the brand apart from generic medical SaaS
- Having no symbol avoids the trap of an icon that ages in 2 years
- The word "honorare" has good rhythm (4 syllables, a firm ending) and carries the wordmark on its own

### Required versions

- **Primary wordmark:** `honorare` in terracotta on pergaminho
- **Light monochrome wordmark:** `honorare` in pergaminho on ink (for dark backgrounds, rare)
- **Dark monochrome wordmark:** `honorare` in ink on pergaminho (versatile use)
- **Favicon/app icon:** the first character `h` or a monogram, in terracotta on pergaminho

### Do not

- An abstract symbol (a droplet, a circle, a cubist monogram, a stylized "h" turning into a heart/cross)
- A logo with a tagline underneath (e.g. "honorare — gestão financeira médica")
- A colored version with more than 2 colors
- A "festive" variation for holidays

---

## 7. Iconography

### Principle
Line icons, uniform weight, sober geometry. **Never healthcare icons** (stethoscope, cross, heart, lab coat, pulse).

### Recommended library
- **Lucide** (free, MIT) — minimalist, consistent weight
- **Phosphor** (free, MIT) — the `Regular` or `Light` variant
- **Heroicons** — use the outline variant, avoid solid

### Rules
- Default size: 16px or 20px
- Default color: secondary ink `#6B6259`
- Weight: 1.5px stroke, **never thicker than 2px**
- No colored fills
- No badges on top of icons (use a number beside it, not a red dot)

---

## 8. Layout and spacing

### Principle
**Calm density.** The physician has to see a lot on one screen (a list of guias, values, statuses), but the screen must not look like a spreadsheet. Solve it with hierarchy and breathing room, not with color.

### Spacing system (4px scale)
4, 8, 12, 16, 24, 32, 48, 64, 96

### Container and width
- Maximum content width: 1200px in the admin
- Physician PWA: full-width up to 480px, then centered at 480px

### Key components

- **Cards:** pergaminho-claro background, a subtle 1px border, 8px radius, minimal shadow or none
- **Inputs:** 40px height, a 1px medium border, 6px radius, a terracotta focus ring at 30% opacity
- **Primary buttons:** terracotta, 6px radius, weight 500
- **Secondary buttons:** ink outline, transparent background
- **Tables:** zebra striping with pergaminho/pergaminho-claro, **not** heavy grid lines
- **Status badges:** an earthy-family background, no border, weight 500, 4px 10px padding

---

## 9. Motion and animation

### Principle
Minimal. Animation serves comprehension, never decoration.

### Rules
- UI transitions: 150–200ms, `ease-out` easing
- No animation on screen changes (the data loading is the feedback)
- No pulsing animated skeleton loaders — use plain text: "Calculando."
- No confetti, congratulations, or micro-rewards
- No hover transforms (scale, rotation)

---

## 10. Practical application — an anti-mistake checklist

Before approving any screen or material:

- [ ] Is there a healthcare icon (stethoscope, cross, lab coat)? **Remove it.**
- [ ] Is there a gradient? **Remove it.**
- [ ] Does the text use "Ops!", "Hora de…", "Vamos lá!", "Bora!"? **Rewrite it.**
- [ ] More than 2 colors beyond the neutral palette on screen? **Take one out.**
- [ ] A monetary number in a proportional font? **Switch to tabular.**
- [ ] A primary button in green, blue, or purple? **Back to terracotta.**
- [ ] Emoji in product text? **Remove it.**
- [ ] A mascot, an illustration of a person, a 3D icon? **Remove it.**
- [ ] A success message that celebrates too much? **Cut it by 50%.**
- [ ] An error message blaming the user ("Você esqueceu de…")? **Rewrite it in a factual tone.**

---

## 11. Validation backlog

Before treating this guide as final:

1. **Test the palette on real screens** with real data (a list of 50+ guias, a dense table).
2. **Test contrast on mobile** in strong light (the physician PWA will be used in a hospital, a clinic, a car).
3. **Validate the voice with 3–5 of the customer's physicians.** Show 3 versions of a message and ask which they prefer and why.
4. **Validate the wordmark with a professional eye.** Ideally a brand designer for 1–2h, even paid one-off.
5. **Check accessibility.** WCAG AA contrast at minimum. Does terracotta on pergaminho pass? Does verde-musgo on verde-musgo-claro pass?
6. **Decide between IBM Plex Sans, Inter, and Geist.** Test all three in the same mockup and choose.

---

## 12. How to use this guide

### In Claude Design
Paste sections 4 (palette), 5 (typography), 6 (logo), and 8 (layout) as the project's initial context. Add the attribute "calm modern, direct voice, warm off-white" as the style descriptor.

### With a freelance designer
Send the whole guide as the brief. Ask specifically for: the final wordmark in SVG, a color system documented in Figma, a tested type pair, and 3 key screens (login, guia list, guia detail).

### In the code (Angular)
Translate the palette into CSS variables on `:root`. Typography via `@font-face` or a Google Fonts link. Components following section 8. Lucide or Phosphor as the icon package.

---

*Version 0.1 — a foundational draft. Update it as real decisions appear.*
