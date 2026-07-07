# AOR Design System: Extraction Brief

You are extracting the design system for Attorneys On Retainer (AOR), law firm-backed self-defense legal protection. The single source of truth is AOR_Brand_Center_v2.html: a self-contained, rendered design system with live components, both light and dark themes, and machine-readable tokens (Section 18 contains the full CSS custom properties and JSON token sheet).

## Extract exactly this

COLORS (six, with strict roles):
- AOR Blue #00002F: primary, structure, headers, primary buttons, dark bands
- AFF Blue #2E4A7D: links, secondary buttons, supporting structure
- Light Blue #AEDBFF: fills and accents only, NEVER text; becomes the primary button color in dark mode
- Catskill White #EDF1F6: soft surfaces, label bars
- Maroon #92191E: at most ONE action moment per view; never decoration, never backgrounds
- Green #2E7D32: proof and success only; NEVER a button, NEVER a CTA

TYPOGRAPHY (one DNA, four registers, all licensed via Adobe Fonts kit hew2spn):
- Display: proxima-nova-extra-condensed 800/900, heroes and big numerals only, never below 40px
- System: Proxima Nova Condensed 300 body (17px/1.55), 700 subheads, 800 titles
- Text and UI: proxima-nova 400/600; the only width whose caps take letterspacing (eyebrows 12px, +0.12em)
- Serif accents: proxima-sera 400 + italic for testimony and case citations, max 10 percent of a layout
- Tracking law: lowercase never letterspaced; ALL CAPS +0.05 to +0.12em by size; display lowercase -0.01em

STRUCTURE: strict 8pt spacing grid (4px half-step legal); internal space <= external space always; radius 6 buttons / 8 cards / 12 heroes; container 1120px, reading measure 720px; mobile page margin 20px.

MOTION: weight, settle, steady. UI 120/200/320ms, cubic-bezier(.2,.6,.2,1); entrances settle from -10px; nothing bounces; one pulse element per view max (2.4s cycle); honor prefers-reduced-motion.

COMPONENTS (all rendered live in Section 11): Primary Button (navy, "Become a client"), Secondary Button (outline), Attention Button (maroon, max one per view), Cards, Badges (flex-centered), Alerts, Spec Tables (navy header, zebra rows), Tabs, Accordion, Site Nav, Footer (fat-footer pattern), Hotline Pulse chip.

## Hard guardrails, never violated
- AOR is never called insurance; people are CLIENTS, never members
- Red marks at most one action moment per view; green is never a CTA
- No em dashes in any copy; no lorem ipsum (sample copy in the file is approved AOR voice)
- Dark mode is a full semantic remap (see Section 03): primary flips to Light Blue with navy text

The three companion markdown files (creative thesis, decision rules, typography system) carry the reasoning; treat them as context, and the HTML as the authority wherever they differ.
