# ACADEX — Design System

This document captures the approved visual direction from the ACADEX multi-screen Stitch design package.

## Brand

- **Product:** ACADEX
- **Descriptor:** Student Performance Intelligence
- **Tagline:** Understand Performance. Predict Potential.
- **Personality:** Analytical, trustworthy, calm, and decisive.
- **Style:** Modern enterprise minimalism.

## Design principles

- Crisp tonal surfaces and restrained borders.
- Generous whitespace and clear information hierarchy.
- Semantic color only for meaningful status and interaction.
- No decorative gradients, neon glows, or unnecessary glassmorphism.
- Dark and light theme parity across screens.
- Metrics should use tabular numerals.
- Predictive outputs must be described as estimates.

## Color tokens

### Shared
| Token | Value | Usage |
|---|---|---|
| Primary | #4778E8 | Primary actions and active navigation |
| Primary hover | #3B68D4 | Hover state |
| Success | #16A36A | Positive status / low risk |
| Warning | #D99A35 | Moderate status |
| Danger | #DC6262 | High-risk / error status |
| Info | #4296C6 | Informational state |

### Dark theme
| Token | Value |
|---|---|
| Background | #0B1120 |
| Sidebar | #101827 |
| Surface | #151F30 |
| Elevated surface | #1A2639 |
| Primary text | #F1F5F9 |
| Muted text | #94A3B8 |
| Border | #263449 |

### Light theme
| Token | Value |
|---|---|
| Background | #F6F7F9 |
| Sidebar | #FFFFFF |
| Surface | #FFFFFF |
| Elevated surface | #F9FAFB |
| Primary text | #172033 |
| Muted text | #64748B |
| Border | #E5E7EB |

## Typography

- Typeface: Inter.
- Use sentence case for page titles, section headings, table headings, and buttons.
- Use tabular numerals for KPIs, percentages, scores, and table metrics.
- Small uppercase text is reserved for sidebar group labels.

Suggested scale:
| Role | Size |
|---|---:|
| Main heading | 28px |
| Mobile main heading | 24px |
| Section heading | 18px |
| Card title | 15px |
| Body | 14px |
| Supporting body | 13px |
| Labels | 11–12px |
| KPI | 30px |

## Layout and spacing

- Desktop sidebar: 248px.
- Compact sidebar: 72px.
- Top navigation: 64px.
- Main content max width: 1440px.
- Desktop page margin: 24px.
- Mobile page margin: 16px.
- Base spacing rhythm: 8px, with a 4px half-step.
- Card gutters: 16–24px.

## Shape and elevation

- Small radius: 4px.
- Default radius: 8px.
- Medium radius: 10px.
- Large radius: 12px.
- Avatars and status dots may use full rounding.
- Prefer tonal surface changes and 1px borders over heavy shadows.

## Motion

- Hover and state changes: approximately 100ms.
- Modals and drawers: approximately 200ms entrance.
- Exit transitions: approximately 150ms.
- Respect prefers-reduced-motion.
- Animate only meaningful opacity, transform, and color changes.

## Responsive targets

- Desktop: 1440px and 1280px.
- Tablet: 1024px and 768px.
- Mobile: 390px and 360px.

Mobile layouts should be intentionally designed, not merely scaled down.

## UX and content rules

- Use clear verb-noun action labels such as Add Student, Export CSV, and Generate Prediction.
- Distinguish observed academic records from model estimates.
- Do not silently discard invalid imported rows.
- Explain metric definitions and units.
- Pair predictive results with a clear decision-support disclaimer.
- Do not imply feature importance proves causation.

## Iconography

Use Lucide icons consistently.

## Implementation note

This is the design specification. The final React component library and theme tokens should be implemented and tested against this reference.