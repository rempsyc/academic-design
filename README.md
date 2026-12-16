# Academic Design
**Concept-First Academic Minimalism** · v0.1.1

A personal, discipline-independent design system for Rémi Thériault's university teaching, research, conference and public presentations. The aim is an elegant academic keynote: intellectual substance, memorable concepts, and a calm visual language. Minimalism reduces unnecessary cognitive load, never intellectual depth.

## Start
- Read [presentation principles](guidelines/PRESENTATION_STYLE.md). For courses, add [teaching principles](guidelines/TEACHING_STYLE.md); for results, add [figure standards](guidelines/SCIENTIFIC_FIGURES.md).
- The [original design brief](guidelines/ORIGINAL_DESIGN_BRIEF.md) preserves the complete founding prompt. It is a historical reference; the current guidelines and theme define the working implementation.
- Open [showcase](examples/showcase.html) (rendered, self-contained) or render from the repository root: `quarto render examples/showcase.qmd`.
- `quarto/template.qmd` is a working starting deck; render it in place with `quarto render quarto/template.qmd`.

## New presentation, on any computer
1. Copy `quarto/template.qmd` to your project as `talk.qmd`. Copy `quarto/theme.scss` and `quarto/layouts.css` beside it (or into a local design/ folder; update YAML paths).
2. Copy any assets you actually use, preserving local paths. Replace example content and notes. Choose layouts only when useful.
3. Run `quarto render talk.qmd` and open the HTML. The theme is applied at build time; `embed-resources: true` makes a portable HTML for ordinary offline slides. Check external media separately.
4. Inspect every slide at 1280 × 720 and check navigation, fragments, notes, projector contrast and long headings. Keep source, assets, and generated output in the presentation project as appropriate.

## Adopt in an existing Reveal.js deck
Preserve the content, notes, IDs, slide hierarchy, fragments, citations, and navigation. Copy the pinned design files into the project. In its existing revealjs YAML, set `theme: [default, design/theme.scss]`, add `css: design/layouts.css`, set width/height/margin only after checking existing layouts, and resolve conflicts with old CSS. Apply layouts selectively: add `{.hero}` to a slide heading or wrap comparable text in `::: {.compare-two}`. Do not globally change slide contents or remove important examinable material. Render before and after; verify every slide. Course-specific branding and navigation can remain.

## Other presentation formats
The philosophy is independent of Quarto. For PowerPoint, Google Slides, Keynote, or another authoring system, follow the [format-independent implementation guidance](guidelines/PRESENTATION_STYLE.md#implementation-across-formats). The supplied theme and layout files are specific to Reveal.js, not native templates for other tools.

## Reproducibility
Vendor copies from a specific release or commit; record that version in the presentation README. Do not link directly to a mutable remote stylesheet. A self-contained HTML preserves the rendered appearance even when this repository changes. Versioning: v0.1 is the initial baseline; v0.1.1 clarifies and preserves the original design intent without changing visual assets or theme behavior. See [CHANGELOG.md](CHANGELOG.md).

## Reusable agent prompt
> Apply my Concept-First Academic Minimalism design system. Read AGENTS.md and the appropriate guidelines in the pinned academic-design repository. Use its Quarto theme and layout examples selectively, or equivalent native layouts in other formats. Preserve scientific accuracy, learning objectives, definitions and assessment content. Render and visually inspect every slide at presentation size, apply the final design test, correct layout faults, and report unresolved limitations.

## Layout index
See `examples/showcase.qmd` for the authoring syntax: hero, definition, compare-two/compare-three, empirical-figure, large-illustration, process, hierarchy, activity, transition, synthesis. Classes are opt-in; ordinary Markdown slides work without them.

## Reference material
The local 2026 Mind Lab talk inspired the central concept slides, balanced comparisons, controlled-vignette illustrations and synthesis maps. See `examples/reference-slides/README.md`. The PSY1703 course theme remains independent; its concept-title and assessment alignment precedents inform the teaching guidelines.

### Windows render troubleshooting
If Quarto reports `Could not find data file templates\template.patched` inside a restricted execution environment, use a writable local temporary directory and set TEMP, TMP, and QUARTO_CACHE_DIR for that shell before running Quarto. This is an environment workaround, not a theme dependency.
