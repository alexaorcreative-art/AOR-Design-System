# Claude/LLM Failure Modes: Spacing, Alignment, Animation, Navigation

Added 2026-07-07 after the v2.0 defect round. Sources: empirical studies of LLM-generated code (arXiv 2403.08937 "Bugs in LLM-Generated Code"; arXiv 2512.05239 survey; JS quality analyses reporting undefined variables in 75.3 percent of generated snippets), plus the documented CSS failure catalog (flex axis confusion, padding/margin confusion, box-sizing, line-height vs centering, baseline gaps) and this project's own verified defects.

## JavaScript and interactivity (why "nothing works")

1. UNDEFINED VARIABLES ARE THE #1 LLM BUG. Editing or deleting code that another block depends on (this project: removing the navSearch block deleted the navlinks declaration the highlight code used). Diagnosis: any report of "several unrelated features all dead" means ONE early runtime error, not many bugs. Check the console first, always.
2. SYNTAX CHECK IS NOT A RUNTIME CHECK. node --check passes code that throws on line one. LAW: every build runs a runtime smoke test (stub-DOM execution of the full script load path) before delivery.
3. SINGLE-SCRIPT FRAGILITY. One thrown error kills every subsequent statement in the script element. LAW: independent features live in independent IIFEs, and content NEVER depends on JS to become visible.
4. PROGRESSIVE ENHANCEMENT IS THE CONTRACT. Initial hidden states (opacity 0 reveals, paused demos) are gated behind an html.js class added by the script itself. No JS = fully visible document.
5. HALLUCINATED DOM. Binding to elements that do not exist, or renaming markup without updating selectors. LAW: an automated audit maps every getElementById/querySelector target and every data-* hook to the markup, both directions.

## CSS craft (why it "looks off")

6. CLASS COLLISION. New utility names shadow existing component internals (this project: new .chip filter buttons restyled v1's .swatch .chip color tiles into pills). LAW: prefix new-layer classes and grep the existing sheet for the name before introducing any class.
7. LINE-HEIGHT IS NOT CENTERING. inline-block + padding + inherited line-height = text sitting high (the badge bug). LAW: pills and badges are inline-flex, align-items center, line-height 1, with balanced vertical padding.
8. FIXED-WIDTH LABEL COLUMNS + FLEX-WRAP = RAGGED ROWS. Wrapping flex rows with a fixed-width label misalign the moment content wraps. LAW: ledger rows are CSS grid with a shared label column and baseline alignment, collapsing to one column under 720px.
9. ASSET BOUNDS ARE NOT CONTENT BOUNDS. SVGs exported from letter-size artboards carry huge transparent margins; wrapping a border around the IMG draws a rectangle around the artboard, not the logo (the clear-space bug). LAW: compute the art's real bounding box and crop the render window to it.
10. AXIS AND BOX CONFUSION (from the catalog): justify vs align swap under flex-direction column; padding used where margin was meant; width 100 percent + padding without border-box. Diagnose with outline debugging before touching values.
11. OPTICAL BEATS MATHEMATICAL, still: after the mechanical fixes, nudge icons and numerals to look centered.

## Navigation and motion (why features feel broken)

12. A FEATURE IS NOT SHIPPED UNTIL ITS EVENT FIRES. Toggles, chips, and search need a click-path test, not a code review. The runtime smoke plus a handler-to-markup audit is the floor; a human click-through is the ceiling and still required.
13. ANIMATION-PLAY-STATE PAUSED + A CLASS THAT NEVER ARRIVES = INVISIBLE CONTENT. Any pattern that parks content at opacity 0 awaiting an observer must be .js-gated and must have a reduced-motion static equivalent.
14. RENUMBERING DRIFT. Moving or renumbering sections breaks anchors and inline cross-references ("see 15"). LAW: cross-references are audited by grep after any structural move, and the palette/nav are generated from the DOM, never hand-copied.

## The three-check delivery law (added to the standing checklist)

A. Runtime smoke: full script executes under stub DOM with zero throws.
B. Bidirectional wiring audit: every JS target exists in markup; every interactive markup hook is bound in JS.
C. No-JS render: with scripting disabled, every word of content is visible and readable.

## Dark mode (added 2026-07-07 after the v2.1 defect round)

15. PARTIAL TOKEN REMAP IS THE #1 DARK-MODE FAILURE. Remapping surfaces and text while component tokens (primary, danger, success, focus, labels) still resolve to light values produces navy-on-black buttons and invisible states. LAW: dark remaps the ENTIRE semantic layer; the primary action becomes the 200 tone (Material dark standard; AOR: Light Blue #AEDBFF with navy on-color); danger and success lift to their documented dark variants (#C24A4E, #5FBF63).
16. HARDCODED ON-COLORS BREAK REMAPS. color:#fff on background:var(--primary) fails when primary lightens. LAW: filled components use their on-token, never a literal.
17. CHARTS ARE CONTENT, NOT CHROME. Inline SVG fills ignore tokens. LAW: every visualization ships a dark palette (scoped fill/stroke remaps, categorical order preserved by descending lightness).
18. LIGHT-DEPICTING DEMOS STAY LIGHT. Exhibits documenting light-surface usage (colored logo on white, the white site header, the light half of a theme comparison) get fixed-light panels with locally re-scoped tokens; inverting them destroys the thing being documented.
19. UTILITY LITERALS (zebra rows, chips, code blocks, kickers) each need explicit dark mappings; grep every background and fill after theme work.
20. THEME SWITCH WITHOUT TRANSITION flashes the whole page; 150 to 300ms on background and color, off under reduced motion.
21. VERIFY BY COMPONENT PAIR: recompute contrast for real pairs (button text on button, bar on card, label ink on label bar) in BOTH themes, not just body on background.

## Process discipline (added 2026-07-07, v2.2 defect round)

22. EVERY PATCH SCRIPT ENDS IN A VERIFIED WRITE. A script that computes a fix, prints success, and exits without saving produces phantom repairs (this project: a structural close was 'applied' twice while the file never changed). LAW: patch scripts write, then re-read and assert the change is present.
23. BREAKPOINT DRIFT. New responsive rules must use the system's existing breakpoints (this project: new mobile rules at 1200px against the shell's 1024px created a broken in-between band). LAW: take a breakpoint census before adding media queries; new values require a reason.
24. INLINE STYLES DEFEAT DOCTRINE. A spacing-normalization layer is useless while inline margin overrides survive; strip inline structural spacing when introducing rhythm rules.
25. INSERTION DEPTH. When injecting new blocks next to existing ones, verify nesting depth by tracing open/close pairs in the region, not by arithmetic in your head (this project: two demo exhibits shipped nested inside a third). The region depth trace is cheap; run it after every structural insert.
26. TRANSITIONS DO NOT REPLAY. Class-toggle transitions ignore the reset trick that restarts keyframe animations; anything with a Replay control must be a keyframe animation, and replay is remove-class, force reflow, re-add-class on the container.
27. DASH-DRAW ON STRETCHED SVG. stroke-dasharray on a preserveAspectRatio="none" rect distorts per side; use pathLength normalization AND expect visual drift, or prefer a looping patrol segment over a one-shot draw.

## Animation engineering (added 2026-07-07, v2.3 defect round)

28. PLAY-STATE CANNOT RESTART A FINISHED ANIMATION. Toggling animation-play-state only pauses/resumes; once an animation completes it will not run again. LAW: the trigger class APPLIES the animation (base state holds only the hidden pose); replay = remove class, force reflow, re-add class. (Confirmed by the standard CSS restart technique: remove the animation, trigger reflow, reapply.)
29. NEVER transition:all; list properties explicitly (Collinsworth/Comeau; unexpected properties animate later otherwise).
30. INTERACTIVE-ONLY MOTION. Hover states belong to elements that do something; lifting static info cards is a false affordance (Kowalski). Text animation is used once, purposefully (this system: the hero eyebrow tracking-settle and two counting numerals), never as ambient decoration.
31. THE POLISH SET THAT READS AS CRAFT (Kowalski/Freiberg school): ease-out everywhere, 120 to 240ms, transform/opacity only, active states press down 1px, links raise their underline, rows respond to scanning. Applied globally, disabled under reduced motion.
