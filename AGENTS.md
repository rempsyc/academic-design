# Academic Design agent instructions

This is a reusable design system, not a course, lab or single talk. Version 0.2.0.

1. Read README.md and guidelines/PRESENTATION_STYLE.md before authoring any presentation. For a teaching deck also read guidelines/TEACHING_STYLE.md; for figures read guidelines/SCIENTIFIC_FIGURES.md.
2. Inspect examples/showcase.qmd and its rendered HTML for syntax and visual rhythm. Use the smallest appropriate layout vocabulary; plain Markdown is preferred to custom per-slide CSS.
3. Preserve the destination project's content, local instructions, navigation, notes, citations, assessment details, and edits. Adapt the system rather than forcibly replacing a course's conventions.
4. Name theoretical concepts directly. A question is appropriate when the slide actually asks the audience to think or decide.
5. Source evidence carefully. Distinguish real empirical results, schematic examples, and simulated data. Never fabricate citations or infer certainty from visual appearance.
6. Pin or vendor the theme and layouts; retain the exact version with the presentation source. Do not rely on mutable links. Keep published HTML self-contained where possible.
7. Render with Quarto or the destination format's native renderer. Inspect every slide at its intended dimensions (default 1280 × 720 for Reveal.js). Check the longest headings, text sizes, visual balance, labels, citations, contrast, overflow, navigation, notes, and authoring source. Apply the eight-question final design test in guidelines/PRESENTATION_STYLE.md. Correct defects and re-render; an exit code is not visual verification. Explicitly report any limitation on visual inspection.
8. Never push or publish this repository without Rémi's approval. Avoid new dependencies unless necessary. If something is missing or a trade-off is necessary, report it explicitly.
9. Default to a separate, restrained title page: title and presenter name, with a short subtitle, affiliation, event, date or meeting context only when useful. Put the opening question, anecdote or contextual paragraph on the first content slide or in notes. Use `.title-page` for the cover, not `.hero`; a single-slide deliverable or a deliberately coverless sequence is an exception.
10. When Rémi supplies additional examples he likes, compare them with prior references. Record recurring preferences separately from context-specific choices and propose targeted changes with a rationale. Do not impose a feature merely because it appears in one deck.

Reusable cross-project prompt: see README.md.
