# AOR Design System

The design system for Attorneys On Retainer: law firm-backed self-defense legal protection. People are clients, never members. AOR is never described as insurance.

## Layout of this repository

- `tokens/` machine-readable design tokens (CSS custom properties + JSON)
- `styles/aor.css` the complete stylesheet: base, components, motion, light + dark themes
- `components/index.html` a lean sheet showing the stylesheet in use
- `docs/brand-center.html` THE CANONICAL REFERENCE: every component, state, rule, and both themes, fully rendered and self-contained
- `docs/*.md` the reasoning: creative thesis, decision rules, evidence ledger, typography law, failure-mode checklist
- `assets/logos/` trademark lockups (SVG) plus internal-use A marks
- `fonts/` embedded core weights + Adobe Fonts kit instructions

## The five rules that are never broken

1. Six colors with strict roles: AOR Blue #00002F structure, AFF Blue #2E4A7D links/secondary, Light Blue #AEDBFF fills never text (and the dark-mode primary), Catskill #EDF1F6 soft surfaces, Maroon #92191E at most one action per view, Green #2E7D32 proof only and never a CTA.
2. One type DNA, four registers (Extra Condensed display / Condensed system / Nova text-UI / Sera accents). Lowercase is never letterspaced; caps always are (+0.05 to +0.12em).
3. Strict 8pt spacing; internal space never exceeds external; radius 6/8/12; mobile page margin 20px.
4. Motion is weight-settle-steady: 120/200/320ms ease-out, nothing bounces, one 2.4s pulse per view max, reduced-motion always honored.
5. Dark mode is a full semantic remap, not an inversion (see brand-center Section 03).

Start at `docs/extraction-brief.md`, then `docs/brand-center.html`.
