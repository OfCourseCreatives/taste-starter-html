# Design system

Move 03 of 7: create your design system (the rules before the pages).

Fill this in after your references, your goal and `BRAND.md`. Then `css/tokens.css` is
updated to match. Every value here must also exist in `css/tokens.css`.

## Palette

| Name | Hex | Use |
|---|---|---|
| [NAME] | [#HEX] | Page background |
| [NAME] | [#HEX] | Cards and alternate sections |
| [NAME] | [#HEX] | Text |
| [NAME] | [#HEX] | Secondary text |
| [NAME] | [#HEX] | Accent: buttons and links |
| [NAME] | [#HEX] | Borders |

Token names: `--color-bg`, `--color-surface`, `--color-text`, `--color-muted`, `--color-accent`, `--color-border`.

## Type pairing

- Display font: [FONT NAME]
- Body font: [FONT NAME]
- Why this pairing: [ONE SENTENCE. The reason, tied to the brand.]
- The one typographic idea: [FOR EXAMPLE: one script word in a serif headline]

## Voice (short version, full version in BRAND.md)

- Sounds like: [3 WORDS]
- Never sounds like: [3 WORDS]
- Words we never use: [LIST]

## Type scale

| Step | Size | Used for |
|---|---|---|
| xs | [SIZE] | Labels |
| sm | [SIZE] | Notes, captions |
| base | [SIZE] | Body text |
| lg | [SIZE] | Lead paragraphs |
| xl | [SIZE] | Large quotes, h3 |
| 2xl | [SIZE] | h2 |
| 3xl | [SIZE] | h1 |

## Spacing

- Base unit: [SIZE]
- Section spacing: [SIZE]
- Rule of thumb: [FOR EXAMPLE: "generous: more space than feels necessary"]

## Shape

- Corners: [SQUARE or ROUNDED, with the radius]
- Borders or shadows: [PICK ONE]

## Never rules

1. Never [RULE]
2. Never [RULE]
3. Never [RULE]
4. Never [RULE]
5. Never [RULE]

## Imagery rules

- Photos: [WHAT KIND, WHAT TREATMENT]
- Illustration or icons: [YES OR NO, AND WHAT STYLE]
- Crops and ratios: [RULES]
- Alt text: [HOW IT IS WRITTEN]

## Motion rules

- [WHAT MOVES, IF ANYTHING]
- [SPEED AND EASING]
- Nothing loops. Nothing bounces. Everything respects `prefers-reduced-motion`.
