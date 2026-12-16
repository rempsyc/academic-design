# Concept-First Academic Minimalism

## Philosophy
A presentation is an intellectual journey, not a document projected onto a wall. Give each slide one central idea, with sufficient evidence and qualification to understand it. Aim for the elegance of an academic keynote, thoughtfully typeset book, or museum exhibition. Reduce extraneous load, not conceptual depth.

## Composition
- Name the concept first: **Deontology**, **Social categorization**, **Sampling variability**. A finding slide can state its supported takeaway. Reserve explicit questions for dilemmas, activities, or genuinely interrogative material.
- Use a prominent serif heading, a highly legible sans-serif body, and one deliberate emphasis. On a 1280 × 720 canvas, the defaults are 32 px body, 49 px regular headings, 78 px hero titles. These are design targets, not a reason to shrink text to fit.
- Use generous outer margins; distribute content intentionally across the slide. Symmetry suits equivalent comparisons; asymmetric compositions should reflect unequal informational weight. Whitespace is purposeful, not leftover.
- Use a coherent visual vocabulary: ivory canvas, charcoal type, sage, blue and gold for meaningful distinctions. Avoid decorative labels, rounded cards, inconsistent icons, excess outlines, gradients and stock corporate ornament.
- A concise definition, diagram, image, or chart should do the intellectual work. Avoid duplicating a visual with a paragraph saying the same thing. Use parallel baselines for comparable items. Keep labels adjacent to their references.
- Show each change with a distinct view where necessary. For controlled comparison keep irrelevant visual details fixed. A sequence needs consistent visual coordinates and clear order.

## Title page and first content slide

By default a standalone presentation begins with two distinct slides, each with a different purpose:

| Title page | First content slide |
| --- | --- |
| Identifies the presentation and its presenter(s). | Initiates the intellectual journey. |
| Title and author name are the default. | A concept, concrete phenomenon, genuine question, dilemma, illustration or key finding, depending on the audience and purpose. |
| Add a concise clarifying subtitle, affiliation, event, date, or meeting context only if relevant. | Context paragraphs, anecdotes and prompts belong here or in the speaker notes. |
| A calm visual hierarchy with generous space; optional restrained visual identity. | A purposeful composition appropriate to the content, not necessarily the same layout as the cover. |

Use `.title-page` in Quarto for the cover and reserve `.hero`, `.definition`, `.activity`, or another content layout for the next slide. The title page normally contains no hook or context paragraph. A clarifying subtitle is optional and does not replace an opening slide. Preserve a meaningful existing cover when adapting a deck; omit a separate title page for a single-slide deliverable or a deliberately coverless sequence.

See the first two slides of [the showcase](../examples/showcase.html) and the [side-by-side example](../examples/reference-slides/title-and-opening.png) drawn from the discussion with Émilie Ringuet. The same distinction is visible in the 2025 self-monitoring talk and the 2022 SELF talk; their particular colors, QR code, illustrations and event metadata are context-dependent choices, not universal requirements.

### Palette and typography defaults

The implemented v0.1 theme (unchanged in v0.1.1) refines the original brief's colors to use darker accents for readability on the ivory background. These are the current Reveal.js defaults, not a requirement to override an existing project's theme.

| Role | Original brief | Implemented default |
| --- | --- | --- |
| Warm ivory background | `#F7F2DF` | `#F7F4E9` |
| Charcoal text | `#333333` | `#333333` |
| Sage | `#547B70` | `#42695D` |
| Blue | `#56758B` | `#426783` |
| Gold | `#B49A61` | `#80663B` |
| Neutral lines | `#B9AD8E` | `#C9C0AD` |

Muted supporting text is `#625F57`. The theme uses Georgia/Palatino serif headings and Segoe UI/Arial sans-serif content. For other formats, the original brief provides approximate starting sizes: 56–80 pt hero titles, 36–48 pt headings, 28–36 pt primary content, 22–28 pt secondary explanations, 18–24 pt figure labels, and 12–16 pt references. Adapt to the actual canvas and viewing conditions rather than treating nominal sizes as interchangeable across renderers.

## Intellectual rhythm
Introduce a memorable concept; define it; make it concrete; show mechanism and evidence; qualify what remains uncertain; reconnect it to the larger framework. Alternate quiet hero slides with more substantial evidence and activity slides. Use section transitions only when the audience's mental map benefits. Build complex ideas progressively across slides or purposeful fragments, preserving an intelligible final state. Avoid fragmenting related definitions so much that the audience cannot compare them.

## Presenting and revisiting
Slides should support speech, not force the presenter to read paragraphs. Use notes for delivery timing, explanations, references, optional examples, and debriefs. Provide enough on-slide information for a screenshot to communicate the central claim without narration. If content must stand alone, provide a companion study document or intentionally fuller slides rather than removing qualifications. Notes in self-contained HTML are not private.

Use concise author–year citations on relevant slides and provide complete references in a bibliography, reference slides, or an accessible companion document. Clearly distinguish scientific findings, theoretical interpretations, illustrative examples, and original hypotheses. Synthesis slides should name the key concepts and their relationships explicitly, not rely on vague slogans.

## Implementation across formats

- Inspect the existing source, master layouts, assets, and notes before making changes. Preserve successful designs and established project conventions.
- For Quarto/Reveal.js, vendor the theme and CSS from a pinned version; use the documented classes selectively and keep figures reproducible.
- For PowerPoint, Google Slides, Keynote, or another presentation system, recreate the visual hierarchy through its native theme, slide masters, reusable layouts, styles, and editable text, diagrams, and charts where practical. Map the documented layout archetypes to native equivalents rather than trying to apply Reveal.js CSS directly.
- Favor consistent margins, meaningful colors, legible type, editable content, and preserved speaker notes and citations. Avoid unnecessary dependencies and unrelated redesigns; do not flatten entire slides into images just to match the appearance.
- Export or render the actual delivery format, including any PDF or HTML handout, and inspect it at its intended dimensions. Check navigation, fonts, media, notes, and portability as applicable. Report unsupported features or any limitations on visual inspection.

## Final visual inspection (mandatory)
Render the exact deck to be shared. Review overall rhythm, then each slide individually at presentation size. Confirm heading wrapping, adequate line spacing, aligned columns, readable citations/axes, correct alt text, meaningful contrast and no clipping. Check longest headings before duplicating layouts; reserve space for their full height. Confirm fragments and links work and chapter navigation remains intact. Verify every figure, factual claim, comparison, and qualification against the source. Fix the source, render again, inspect again. Review the deck on a projector when possible.

## Final design test (mandatory)

Before finalizing, ask of every slide (retained verbatim from the original design brief):

1. Can the audience identify the central idea within a few seconds?
2. Is the most important information visually prominent?
3. Is the available space used intentionally?
4. Is everything readable from the back of a classroom?
5. Does the slide help the presenter explain the material?
6. Is the content scientifically and pedagogically appropriate?
7. Would removing anything improve the slide without losing meaning?
8. Does the slide look deliberately designed rather than automatically generated?

Revise any slide that fails a relevant test. If actual visual inspection is unavailable, explicitly report that limitation rather than claiming verification.

## Established preferences from the Mind Lab design process
- For English slide titles, default to Title Case for named concepts and topical headings. Use normal capitalization in French and prose.
- Use illustrations and SVG diagrams when they clarify the idea, not merely to fill space. Avoid dense upper-left clusters, oversized citations, repetitive question titles, and generic disclaimers.
- For a pedagogical dilemma, use personal experience or a concrete judgment first, then empirical evidence, then an explanation. Maintain controlled comparisons and meaningful audience participation.
- Keep notes concise: finding, material qualification, transition, optional question. Inspect SVGs directly for text alignment, arrow directions, label size, geometry, gaps, legends and clipping.
- When trade-offs arise, prioritize scientific accuracy, pedagogy, ease of delivery, concision, and then visual polish. Preserve useful prior designs rather than rebuilding them gratuitously.

## Evolving the design system from examples

When the presenter shares a presentation they like, compare its actual slides with previous reference examples. Record the source, the design choice, the evidence that it recurs (or is context-specific), and the intended use. Promote recurring or explicitly requested choices to defaults; retain one-off solutions as optional patterns. Propose narrowly scoped changes with their rationale, examples and possible trade-offs, rather than copying one deck's style wholesale. Keep a record in [reference observations](../examples/reference-slides/STYLE_OBSERVATIONS.md).
