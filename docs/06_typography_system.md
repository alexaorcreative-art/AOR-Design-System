# The AOR Typography System v2: One DNA, Four Registers

Added 2026-07-06 after kit hew2spn audit. This file is the type law. Sources: Butterick's Practical Typography (letterspacing, retrieved 2026-07-06), Material Design type scale (letterspacing values by size), Apple San Francisco dynamic tracking (size-specific spacing; tighter above 20pt), Mark Simonson Studio (Proxima Sera companion documentation: same x-height, same cap height, matched figure styles), Sofie Beier and MIT AgeLab/Monotype legibility research (narrow letterforms and light weights lose legibility at small sizes and long durations), Hyndman (round = friendly, heavy = strength).

## The answer to "do the best brands use one font?"

The world-class pattern is not one font file and not two random fonts. It is ONE TYPOGRAPHIC DNA expressed in designed registers: Apple runs San Francisco alone with engineered optical sizes and dynamic tracking; Airbnb runs Cereal alone; Uber runs Uber Move alone; Spotify runs Circular alone; IBM runs Plex as a superfamily (sans, serif, mono drawn together); Stripe runs Sohne with its own mono sibling. When a serif appears in these systems it is a DESIGNED COMPANION, not a stranger. Mark Simonson built Proxima Sera in 2022 specifically as that companion: identical x-height, identical cap height, matched proportions and figure styles. The kit already contains the correct world-class architecture. We use it and cut the strangers.

## Kit audit (hew2spn, retrieved 2026-07-06)

IN THE SYSTEM:
- proxima-nova-extra-condensed (200-900 + italics): Register 1, DISPLAY
- proxima-nova-condensed (200-900 + italics): Register 2, SYSTEM (the confirmed v1 voice)
- proxima-nova (100-900 + italics): Register 3, TEXT AND UI
- proxima-sera (100-900 + italics): Register 4, COUNSEL (serif companion)

OUT, WITH REASONS:
- guildhall, guildhall-compressed/-condensed/-extended/-wide: display block lettering, one weight per width. No weight range means no hierarchy; the varsity-block voice pulls toward athletic Americana the brand explicitly avoids; role collides with Register 1. Status: merch-exploration only, with Alex's approval, never web, ads, or documents.
- snug-variable: rounded, soft display. Round forms read friendly and playful (Hyndman); the opposite pole of weight and steadiness. Out entirely.
- rocinante-titling-variable: tall condensed titling; occupies exactly Register 1's slot. Two condensed display voices split the brand's face. Extra Condensed wins on DNA match and weight range. Out.
- KIT HYGIENE: before production landing pages, slim the web project to used weights only (XCond 800/900; Cond 300/700/800; Nova 400/600; Sera 400 + 400 italic + 600). The full kit is fine for the Brand Center document.

## The role scale

Print pt = web px x 0.75. Fallback stacks: XCond and Cond fall to "Proxima Nova Cond" (embedded) then Arial Narrow; Nova falls to Arial/Helvetica; Sera falls to Georgia then Times New Roman.

| Role | Family and weight | Size / line height | Tracking | Case | Use |
|---|---|---|---|---|---|
| Display Hero | XCond 900 | fluid 64 to 128px / 0.95 | -0.01em | Caps or sentence | One per page: heroes, posters, covers, thumbnails |
| Display Sub | XCond 800 | 48 to 64px / 1.0 | -0.005em | Sentence | Section openers, big claims |
| Stat Numeral | XCond 800, tabular lining | 40 to 96px / 1.0 | 0 | Numerals | 24/7/365, counts, money structures |
| H1 | Cond 800 | 40px / 1.05 | -0.02em | Sentence | Page titles (v1 confirmed) |
| H2 | Cond 800 | 30px / 1.1 | -0.01em | Sentence | Major subsections (confirmed) |
| H3 | Cond 700 | 22px / 1.2 | 0 | Sentence | Card titles (confirmed) |
| H4 | Cond 700 | 18px / 1.3 | 0 | Sentence | Minor heads (confirmed) |
| Body | Cond 300 | 17px / 1.55 | 0 | Sentence | Default reading text (confirmed; never smaller) |
| Longform | Nova 400 | 17px / 1.6 | 0 | Sentence | Articles, legal pages, extended reading (normal width endures; condensed fatigues: Beier, MIT AgeLab) |
| UI / Buttons | Nova 600 | 16px / 1.2 | 0 | Sentence | Buttons, inputs, nav items |
| UI small | Nova 600 | 13 to 14px / 1.3 | +0.01em | Sentence | Dense UI labels, table headers |
| Eyebrow | Nova 600 | 12px / 1.4 | +0.12em | ALL CAPS | Kickers, labels. CHANGED from Cond 700 +0.14em: tracked caps belong to the normal width (Butterick 5 to 12 percent band; condensed caps fight added air) |
| Caption | Cond 300 | 14px / 1.55 | 0 | Sentence | Floor size; below 14px use Bold 700 or cut the text |
| Testimony / Pull quote | Sera 400 | 24px / 1.45 | 0 | Sentence | Client quotes, attorney statements; attribution in Cond 700, 14px caps +0.08em |
| Case citation | Sera 400 italic | inherit | 0 | Italic | Case names and publications, legal convention (Miranda v. Arizona) |
| Editorial serif body | Sera 400 | 17px / 1.65 | 0 | Sentence | AFF-voice articles, letters, certificates. Max 10 percent of any layout |
| Data/labels | Nova 600 | 13px / 1.5 | 0 | As typed | Tokens, specs, timecodes, file paths. MONOSPACE RETIRED 2026-07-07 per Alex: no mono family exists in this system |

## The tracking law (five rules)

1. LOWERCASE IS NEVER TRACKED OUT. (Butterick; Goudy's sheep.) Sole exception: print below 9pt may take up to +0.01em for ink clarity.
2. ALL CAPS ALWAYS GETS AIR: +0.05 to +0.12em (Butterick's 5 to 12 percent band). More air as size shrinks: 18px and up caps +0.05em; 14 to 16px +0.08em; 11 to 13px +0.12em. No caps below 11px exist in this system. (Material overline +0.15em at 10px marks the ceiling; we stay inside Butterick's band.)
3. TRACKING TIGHTENS AS SIZE GROWS (Apple SF dynamic tracking; Material's negative display values): lowercase display at 40px and up runs -0.01 to -0.02em; never beyond -0.025em.
4. WIDTH BEATS TRACKING. Condensed and Extra Condensed lowercase never takes positive tracking; letterspaced caps labels use the NORMAL width, which is what it is for. Extra Condensed caps tolerate at most +0.02em at display sizes.
5. NUMERALS AND SERIF: tabular numerals are never tracked; Sera is never tracked (small caps, if ever used, +0.05 to +0.08em).

## Composition guardrails

- Max two registers per composition block (XCond display over Cond body; Cond heads over Sera quote). Max two weights per register per block. Label furniture (eyebrows, meta chips, source tags) always comes from the Text register and does not count against the two.
- Sera is a companion, not a co-lead: 10 percent or less of any layout, never for UI, never for headlines above H3 scale.
- Italic exists for citations, publication titles, and Sera quotes only. Emphasis is Bold. Never italicize UI.
- Weight does hierarchy, size does structure, width does voice. If a block needs a third voice, the block is wrong.

## Offline and email behavior

The three embedded Cond weights (300/700/800) render without network. Adobe-served registers degrade: XCond to embedded Cond 800, Nova to Arial, Sera to Georgia. Email never uses webfonts: Arial Narrow then Arial (unchanged); serif email accents use Georgia.
