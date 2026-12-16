# Observations from Rémi's presentations

These are dated observations, not a requirement to reproduce an old deck. The source presentations remain unchanged.

| Reference | Observed design choice | Interpretation |
| --- | --- | --- |
| Pédagogie intégrative imbriquée (Émilie Ringuet, 2026), first two slides | A centered concept title and identifying lines, followed by a reflective question and personal/teaching context. | Explicitly requested default: distinguish the title page from the content opening. A meeting may be identified on the cover when relevant. |
| [From Time Management to Motivation Management (2025)](https://remi-theriault.com/slides/self-monitoring_2025-02-14.pdf), first two pages | Topic and subtitle, presenter and affiliation, then an illustrated question (“Where did my time go today?!”). | Recurring separation of identification and engagement. The QR code, long subtitle and illustration are contextual choices. |
| [Does loving-kindness meditation increase giving behaviors? (SELF, 2022)](https://remi-theriault.com/slides/SELF_2022/SELF_2022.html), opening slide source | Centered title, authors, institution and date; the next slide is photographic and the introduction follows. | Recurring explicit cover; first-content format varies by context. The inverse theme, multiple authors, date and photographic opening are event-dependent. |

## Default retained

A standalone presentation opens with a genuine title page, then moves to substantive content. The cover establishes identity and context; the next slide engages the audience. The actual opening may be a question, visual, concept or empirical result. Do not generalize exact colors, alignment, author count, logos, QR codes, or type of opening from isolated examples.

## New examples

For each new presentation, note the source and slides inspected, separate repeated preferences from one-off choices, and propose a focused change only when the evidence or an explicit instruction supports it. Record rationale and trade-offs, test the new pattern in the showcase, and preserve previous successful layouts.

## Corpus audit — 2026-12-16

### Scope and inspection method

Source folder: `C:/github/starter-academic/static/slides`. Audited all presentation files recursively: 12 files, 10 distinct decks (300 slides/pages). Two pairs have identical SHA-256 hashes; duplicates are counted once. The previously reviewed Émilie Ringuet example above is outside this corpus.

| Deck (relative source path) | Format | Slides | Coverage |
| --- | --- | ---: | --- |
| `bem2011.pdf` | PDF | 93 | All pages visually reviewed |
| `ISH_2018/Theriault_ISH_2018.pdf` | PDF | 21 | All pages visually reviewed |
| `NYU_2025/PQO_2025-02-14.pdf` (identical to `self-monitoring_2025-02-14.pdf`) | PDF | 26 | All pages visually reviewed |
| `ASMC_2022/ASMC_2022.html` | xaringan/remark | 7 | All Markdown slide sources reviewed |
| `CPA_2022/CPA_2022.html` | xaringan/remark | 5 | All Markdown slide sources reviewed |
| `SELF_2022/SELF_2022.html` | xaringan/remark | 10 | All Markdown slide sources reviewed |
| `PSY7104_2022.html` | Reveal.js | 52 | All slides captured and visually reviewed |
| `agent_tutorial/agent_tutorial.html` (identical to `agent_tutorial/slides.html`) | Reveal.js | 15 | All slides captured and visually reviewed |
| `fiction/fiction.html` | Reveal.js | 30 | All slides captured; missing asset and empty sections noted |
| `moral-psych_2026.html` | Reveal.js | 41 | All slides captured and visually reviewed |
| **Total** | | **300** | **278 visual captures; 22 source-only** |

PDF pages were rasterized and reviewed in numbered contact sheets; browser decks were navigated through their slide indices (including vertical slides and final fragment states), captured, and checked against their extracted text. This is a comparative style audit, not a projector-size QA certification or a scientific re-review of the claims. The three remark decks depend on an unavailable external remark.js script; the embedded Markdown gives their intended layout, content and image references, not verified visual appearance. Some Reveal decks also request unavailable external fonts/MathJax; the fiction overview references a missing image, and the BEM PDF needed parser recovery. No source presentation was modified. The PDF authoring software was not established.

### Slide-by-slide coverage (grouped by adjacent or recurring layout)

#### BEM (93 pages) — detailed research critique and experimental demonstrations

| Pages | Observation |
| --- | --- |
| 1–6 | Paper/title and presenter/context are identified; article and newspaper excerpts establish the controversy, with markings to direct attention. A source document itself can be a visual object when its wording matters. |
| 7–15 | Definitions and theoretical claims move to research questions, hypotheses, sample and procedure; critique follows specific claims. Brackets group nine experiments; some verbatim text and blocks are much denser than a spoken-presentation default. |
| 16–20 | Task setup, correspondence as evidence, repeated stage-curtain imagery and demonstration/pause isolate the audience experience from the later interpretation. |
| 21, 23, 25, 27, 29, 31, 33, 35–36, 38, 40, 42, 44–46, 48, 50–51, 53, 55 | Repeated experiment headings and hypothesis/method/result structure create consistency across a long series. Bold highlights key conditions and values. Avoid historical crossed-out nonsignificant results: keep estimates visible and interpret them. |
| 22, 24, 28, 30, 34, 37, 41, 43, 47, 49, 52, 54 | Standalone statistical charts give evidence a slide of its own: distributions/points, reference lines, axes and summaries. Maintain readable labels and distinguish results from critique. |
| 26, 32, 39 | Paired stimuli (animal, flower and other photographs) make the experimental manipulation concrete. Keep comparable images in stable positions and only vary the relevant feature. |
| 56–65 | Annotated aggregate table, alternative interpretations, causal arrows, threats to validity and moderators. Red/green symbols require textual labels; tables and diagrams should be made legible rather than copied at publication scale. |
| 66–76 | Visual illustrations, critique and strengths, source articles, metaphor and research-practice recommendations. Alternating visual and explanatory slides works; dense lists belong in notes or companion material unless necessary on-screen. |
| 77–91 | Proposed research plan: phases, hypotheses, repeated group/condition layouts (especially 81, 83, 84), tests and qualifications. Highlight changed elements while leaving the design fixed. |
| 92–93 | Visual conclusion followed by resources, link and graph-related material; a practical ending can follow rather than replace conceptual synthesis. |

This long, early critique is evidence for experimental and evidence-first rhythm, not for adopting all historical decoration, density or authorship conventions.

#### ISH 2018 (21 pages) — clinical research presentation

| Pages | Observation |
| --- | --- |
| 1–2 | Serif title/author/affiliation cover with an inhaler image, then an original article excerpt. The cover image is context-specific, not necessary for every title slide. |
| 3–6 | Objective versus subjective outcomes, article excerpt, diagnosis problem, centered attributed quotation; source material and synthesis alternate. |
| 7–9 | Problem illustrated through a historical portrait and placebo inhaler, then two separate source charts with matching categories and contrasting outcomes. Good case for equal scale/labels when scientifically comparable. |
| 10–14 | Research question receives its own quiet slide; paired Study 1/Study 2 dark slides use a repeated text/photo layout, followed by the procedure and the actual suggestion as a sparse quotation slide. |
| 15–19 | Visual results transition; Study 1 and Study 2 figures use shared visual grammar, then appear side by side (18), followed by a distinct subjective-outcome plot (19). Strong pattern: inspect each finding, then compare them together. |
| 20–21 | Discussion and concise practical conclusion are separate. White space and serif hierarchy recur, but gray body text and some original-chart citations are too faint/small for a modern projection default. |

#### ASMC 2022 (7 slides) — French conference talk (source inspection)

1. Centered inverse cover: research question as the actual research title, authors, institution, date.
2. Introduction: meditation photograph on the right, concise left text and emphasized behavioral outcome with preregistration link.
3. Method: bold labels separate design, three groups, duration and task; additional procedural detail goes into notes.
4. Results: reproducible R command above formatted statistical table.
5. Results graph: centered violin plot and the R code used to generate it.
6. Discussion/conclusion: qualified interpretation, explicitly speculative alternatives and contact invitation.
7. Acknowledgements: collaborator photos with names and funder logos.

The compact conference structure supports code-plus-output where reproducibility matters. Its inverse cover and acknowledgements treatment are contextual.

#### CPA 2022 (5 slides) — English conference talk (source inspection)

1. Centered inverse cover, author list, institution/date and preprint/website links.
2. Research question and methods on one slide, with bold design labels and explanatory notes.
3. Empirical figure and formatted statistical table sharing one slide; density should be checked at presentation size.
4. Discussion: directly states findings, then a possible interpretation and need for further research.
5. Collaborator portraits, funder logo and acknowledgements/authoring credit.

This short talk compresses the research narrative for its time budget; it does not imply that every result must share a slide with its table.

#### SELF 2022 (10 slides) — English conference talk (source inspection)

1. Centered inverse title page with authors, institution and date.
2. Full-bleed contextual photograph with credit in notes.
3. Left-text/right-photo introduction, highlighted behavioral question and preregistration link.
4. Method with bold labels, concise main bullets and extended notes.
5. Participants and allocation shown with R commands and console/table output.
6. R contrast command plus formatted results table.
7. R plotting command plus centered violin plot.
8. Discussion explicitly separates speculation from null result.
9. Conclusion narrows what can be inferred and invites feedback.
10. Collaborator portraits, name captions and funder logos.

SELF and ASMC are closely related versions of the same research, so their similarities are not independent evidence of a universal preference. The more compact ASMC version omits or merges steps, showing useful adaptation to time/audience.

#### PSY7104 2022 (52 slides) — open science and replicability teaching talk

| Slides | Observation |
| --- | --- |
| 1–2 | Ivory cover with course context, name/date, then quiet centered conceptual section opener. Condensed all-cap headings and automatic timestamp are specific to this theme. |
| 3–8 | Alternating full-slide source excerpts, satire, evidence hierarchy, alternative circular metaphor, correspondence and research-cycle diagram. Visuals function as prompts or evidence rather than generic decor. |
| 9 | Separate quiet discussion question; audience participation is explicit. |
| 10–14 | Open-science badges, concept wheel, attributed quotation, revised hierarchy and original registered-report proposal; sequence shifts from category to concrete mechanism. |
| 15–18 | Real-world outreach/social exchange and two empirical figure slides substantiate the discussion. Be selective with screenshots and distinguish anecdote from evidence. |
| 19–23 | Confirmatory/exploratory distinction, big-team-science examples, structural change and an illustrative article. Direct concept titles alternate with examples. |
| 24–30 | Section pause, training/production tension, quality control, resource screenshot, attributed quotation, fragmented expertise and reading-time example. Some quotation contrast is too weak. |
| 31–32 | Intentionally/actually dense prose is followed by a sparse slide about information dilution: an especially instructive contrast. The long prose overflows in the captured view; do not generalize it as a layout. |
| 33–37 | Personal estimates, applied-training proposal, empirical skills-gap chart, article excerpts and dedicated R-script link. Useful progression from problem to actionable resource. |
| 38–46 | Publication critique, comparative chart, estimates, social posts, two-part proposed system, cost-benefit and counterargument. Preserve qualifications and distinguish opinion, evidence and illustrative calculations. |
| 47–52 | Summary divider, causes diagram, humorous illustration, solutions diagram, call to action and discussion questions. Reconnect to a visual model rather than merely repeat bullets; dense network labels need enlargement. |

The consistent cream background, muted blue-gray and quiet section breaks prefigure later preferences. Heavy reliance on screenshots, low-contrast quotes, uppercase condensed headings and raw overflow should not be copied automatically.

#### NYU 2025 self-monitoring / PQO (26 pages) — practical research workshop

| Pages | Observation |
| --- | --- |
| 1–3 | Restrained identity cover with topic, clarifying subtitle, role/lab and QR; separate illustrated audience question; then evidence and functions of self-monitoring. |
| 4–6 | Named principles, attributed book quotation and small cover beside explanation. Source visuals build recognition; historical banners are unnecessary in a new theme. |
| 7–9 | Definition/examples with target gauge, attributed text with emphasized punchline, then contrasting nonexamples in columns. The contrast clarifies the category; page 9 has very dense lists. |
| 10–12 | Three-part workflow diagram, then two actual note-taking screenshots with focused callouts. First map the system, then demonstrate each element. |
| 13–14 | Practical prioritization principle plus cognitive-workspace explanation; source quotes, book covers and actionable emphasis reinforce application. |
| 15–16 | Consecutive spreadsheet views highlight relevant cells/columns. Use cropped or zoomed screenshots and keep unchanged regions stable. |
| 17–21 | Personal tracking results occupy full slides; goal/reference lines, values, uncertainty and time periods support interpretation. The personal time series is an illustrative application, not a group-level inference. |
| 22–24 | Address foreseeable obstacles, reassure about sustainable approximation, recommend simple tools. Plain text can be the correct choice when the information itself matters. |
| 25–26 | Dark-centered takeaway, followed by questions and a directly usable template link/QR. Close with the memorable principle, then give a useful resource. |

White sans-serif slides coexist with dark screenshots, one dark conclusion, and orange banners. The durable preference is for clear structure, examples and usable tools—not a fixed color or font.

#### AI agent tutorial (15 slides) — practical technical workshop

| Slides | Observation |
| --- | --- |
| 1–2 | Minimal white title with event/date, then explicit four-step roadmap. The cover omits an individual presenter name; the workshop context explains why this differs from the personal-cover default. |
| 3–9 | Repeated purple step dividers (3, 5, 7, 9), alternating with practical instructions (4, 6, 8); clear navigation but visible lower-edge clipping on instruction slides in the captured view. |
| 10–12 | Reusable prompt in a bounded text block; corresponding parts/output table and process flow; then concrete example prompt. Some table/flow text is clipped on 11. Separate or resize content instead of shrinking body text. |
| 13 | Interactive tabset of prompt variants. Useful for a live technical reference; noninteractive exports require visible alternatives or companion material. |
| 14 | Dedicated example output with violin/distribution, observations and summary marks; distinguish example/simulated from empirical data. |
| 15 | Readiness checklist and actionable tip. The closing task matches the opening four-step map. |

The purple accent, numbered steps and instructional callouts fit a workshop; they are not a research-talk default. Reuse the organization rather than the saturated palette or oversized blocks.

#### Fiction (30 slides) — research argument and preliminary meta-analysis

| Slides | Observation |
| --- | --- |
| 1–4 | Minimal title/subtitle/status (no presenter); research question; intended three-argument overview has missing image (3); 4 is an empty slide section. |
| 5–10 | Blue and gold argument dividers; conceptual contrast in two columns (6); comparison of measured versus unmeasured outcomes with table (9); 7 and 10 are empty slide sections. |
| 11–15 | Red argument divider, dataset table, standalone forest plot, published benchmarks, reanalysis table with qualifications and takeaway callout. Keep sample/eligibility distinctions explicit and forest-plot detail legible. |
| 16–22 | Paired distributions, moderator table, paired mean-effect plots, thematic table, visualization of pattern, tested/untested comparison, funnel plot. The sequence alternates exact numbers with visual patterns and distinguishes the research gap. |
| 23–24 | Argument summary in callout; 24 is an empty slide section. |
| 25–30 | Synthesis divider, three-branch argument diagram, research directions, connections to existing work, action/decision list and final combined visual/text summary. Some dense content runs below the captured slide edge (notably 27/30). |

The semantic use of section colors and the argument-to-synthesis structure are valuable; explicit slide numbers and filenames should not excuse blank/missing content. External font/MathJax errors and an absent asset limit faithful appearance in this local rendering. The empirical conclusions are preliminary; the audit does not validate them.

#### Moral Psychology 2026 (41 slides) — conceptual lecture with audience participation

| Slides | Observation |
| --- | --- |
| 1–2 | Restrained warm-ivory serif title page with author, lab, event and date; separate definitions/questions distinguishing ethics from moral psychology. |
| 3–6 | Repeated Heinz diagrams with only recipient relationship changed; empirical difference chart and explicit conceptual debrief follow. Exemplary controlled comparison sequence. |
| 7–12 | Paired trolley dilemmas with purpose-built diagrams, directly labeled comparison, more detailed country data, interpretation, then what/who/how conceptual synthesis. Evidence feeds the model. |
| 13–20 | Quiet concept-first slides for the three ethical traditions (13, 15, 17), applications (14, 16, 18), aligned three-way comparison (19) and two-way conceptual tension (20). Consistent typography gives memorable terms their own space. |
| 21–23 | Parallel process diagram contrasts reasoning/intuition; paired illustrations prompt judgments; mapped foundation categories introduce the next series. |
| 24–29 | Six centered concept/scenario/question slides share stable structure, sparse content and a consistent question separator. The audience can devote attention to the changed scenario and judgment. |
| 30–31 | Directly labeled effect/uncertainty graph followed by integrative diagram linking reasoning and intuition with culture/beliefs. |
| 32–33 | Source slides separated by topic; complete references are useful after delivery, but small text should be treated as a reference rather than projected reading. |
| 34–37 | Supplementary explanatory hypothesis and diagrams, controlled intention comparisons and empirical result. The main deck stays lean while detail remains accessible. |
| 38–41 | Regional small-multiple-like country comparison charts reuse the same units, scale, legend and position. Data labels are relatively small; enlarge if used for live discussion. |

This recent deck is the closest match to Concept-First Academic Minimalism: coherent ivory/charcoal/muted-accent palette, concept titles, controlled cases, quiet pauses, explanatory graphics, meaningful captions and an integrative thread. Its specific serif body, Buddhist examples and event identity remain contextual.

### Recurring preferences vs. contextual choices

| Recurring pattern | Cross-deck evidence | What to retain |
| --- | --- | --- |
| Genuine title page; distinct substantive start | Émilie, NYU 1–2, Moral 1–2, SELF 1–3, ISH 1–2, PSY7104 1–2, AI 1–2, Fiction 1–2 | Strong default already implemented. Include presenter by default, but preserve deliberate exceptions. |
| Conceptual or practical roadmap, revisited in synthesis | PSY7104 47–52, Moral 12/31, Fiction 2–3/26–30, NYU 10–16/25, AI 2/15 | Name the organizing ideas; show how pieces relate, then return to the map. A roadmap should reflect real structure, not boilerplate. |
| One concept or question receives visual breathing room | ISH 6/10/14, PSY7104 9/24/28/47, Moral 13–18/24–29, NYU 2/25 | Quiet concept, question or section slides are useful pacing tools. Not a requirement to add dividers to short talks. |
| Controlled comparisons and repeated layouts | BEM experiment sequences and 81/83/84; ISH 8–9/11–12/16–19; Moral 3–4/7–8/24–29/38–41; NYU 15–16 | Keep common elements, positions, scales and labels stable; isolate the changed element and show side-by-side synthesis when useful. |
| Evidence-first graphic slides interleaved with explanation | BEM 22–54; ISH 8–9/16–19; ASMC 4–5; SELF 6–7; NYU 17–21; Fiction 13–22; Moral 5/9–10/30 | Let a graph carry the evidence; include meaning, units, comparison, uncertainty and necessary qualification. Tables for exact estimates, plots for patterns. |
| Real examples before or alongside abstract concepts | Moral dilemmas, PSY7104 screenshots, BEM demonstrations, ISH procedure photos, NYU tool screenshots, AI prompts | Prefer real task, stimulus, worked example or purpose-built diagram over generic illustration. Annotate or crop source artifacts to the focal evidence. |
| Direct headings and selective emphasis | Across formats: methods/results in conference talks, named principles in NYU, direct ethical concepts in Moral, arguments in Fiction, practical commands in AI | Use wording suited to the function: concept names, findings, genuine questions, instructions. Bold the meaningful distinction, not every sentence. |
| Practical, qualified endings | SELF/ASMC explanations and contact, CPA discussion, ISH conclusion, NYU resource, PSY7104 questions, AI action, Fiction next steps, Moral synthesis/supplement | Conclude with what was learned, then optionally provide the next action, open question or resource. Preserve uncertainty and appendix access. |

Context-dependent: an ivory vs white or inverse background, serif vs sans-serif, condensed all-caps headings, saturated division colors, cover imagery and QR codes, full-slide articles/social posts, collaborator portraits and logos, R code, tabsets, clickable templates, number of transitions, and level of methodological detail. Their usefulness depends on audience, format and time. The recurring structural choices are more stable than the exact aesthetic. In particular, the early cream PSY7104 deck and recent Mind Lab deck support the warm palette as a good default, but the white NYU, ISH and research decks show that it is not a universal preference.

### Targeted proposed changes (not implemented in this audit)

The v0.2.0 guidelines already encode most findings. Do not add a new class or change the base palette merely because it appeared repeatedly.

| Priority | Proposal | Rationale and trade-off |
| --- | --- | --- |
| High | Add an explicit worked-example / controlled-comparison sequence to the showcase: stable scenario A, matching scenario B, then an evidence or side-by-side synthesis slide. | Repeated across BEM, ISH, NYU and Moral. Existing layouts may suffice; avoid inventing a class unless repeated authoring friction warrants it. |
| High | Clarify the evidence-first pattern: one graph can occupy the slide, accompanied by a concise supported takeaway and readable units, sample/context, uncertainty and source. Give separate dense tables/secondary results their own slide or supplement. | Recurs in all research-oriented formats. Avoid requiring a slogan or hiding null findings; the chart and qualification must remain visible together. |
| Medium | Add optional workshop/demo example: roadmap → one real artifact or reproducible code/output → action/checklist. | NYU, AI, PSY7104, SELF/ASMC. Use native Markdown, code and existing layouts first; do not impose steps, tabs or callouts on theoretical talks. |
| Medium | Add a source-artifact rule: crop to the important region, label or annotate the relevant feature, cite the original, and keep the full artifact available in notes or resources. | Numerous article, screenshot, quotation and spreadsheet slides; a photograph or source artifact may be useful evidence but small screenshot text is not automatically readable. Protect private details. |
| Medium | Show a roadmap that returns as an integrative summary, plus an optional actionable resource/discussion slide after the synthesis. | Strong cross-format evidence. Keep dense supplementary figures and references accessible without interrupting main conceptual narrative. |
| High (QA) | Strengthen the portability check for archived/exported HTML: local assets, scripts/fonts, no empty section, correct slide numbering, final fragments and bottom-edge overflow. | Concrete failures found in Fiction and the xaringan external dependency; AI and PSY7104 showed clipping. The existing visual QA requirement is right; make these failure modes explicit. |

Suggested order: preserve the current default cover and concept-first vocabulary; implement the comparison and evidence examples first, then the optional workshop and source-artifact patterns. Test any changes in the native Quarto showcase at its intended dimensions. This is a proposal based on the audit, not a claim that every historic deck exemplifies today's preferences or a redesign of the source decks.
## Additional PowerPoint references — 2026-12-16

### Scope and method

Three additional original PowerPoint presentations supplied by Rémi, spanning a theory seminar, doctoral project defence, and completed doctoral defence. All 229 slides were inspected in presentation order, including supplementary slides. The PPTX slide XML was extracted for headings/text and the three unchanged source decks were copied to scratch for export via LibreOffice Impress (PowerPoint automation was unavailable). All 229 PDF pages were rasterized and reviewed in numbered contact sheets. The static export does not establish animation order, video/audio playback, or exact PowerPoint font rendering. No source deck or associated research materials were edited. Private source paths are abbreviated below; the reference record describes design, not participant-level data.

| Reference | Source (relative to Box/UQAM) | Slides | Coverage |
| --- | --- | ---: | --- |
| Theory seminar, 2019 | `Courses/2018-2019/Hiver 2019/PSY 7124 - Séminaire sectoriel social - Partie II/Présentation d'une théorie/Hofmann2009_présentation_Rémi.pptx` | 28 | 28 visual pages plus slide XML |
| Doctoral project defence, 2021 | `Courses/2020-2021/PSY8331 - PRD/Défense/Défense.pptx` | 55 | 55 visual pages plus slide XML |
| Doctoral thesis defence, 2024 | `Dandeneau/Projets/Etude 2 -- Varela Meditation Project/Paper/Thesis/Soutenance/Soutenance.pptx` | 146 | 146 visual pages plus slide XML |
| **Additional total** | | **229** | |
| **Combined audit (including earlier folder)** | **13 distinct decks** | **529** | **507 visual pages; 22 source-only remark slides** |

### Hofmann theory seminar (2019; 28 slides)

| Slides | Observation |
| --- | --- |
| 1–4 | The paper's title and authors act as opening identification rather than a personal cover; black pause, full-slide classical painting and an attributed quotation over artwork establish the long-standing intellectual problem. A scholarly title page and actual first-content slide serve separate functions even here. |
| 5–9 | Paired historical figures, contrasting photographs, a temptation image, portrait with if/then formulation, and an illustrated research imbalance. These are deliberately visual prompts, not paragraphs. Full-bleed photography and historical imagery can carry the oral explanation. |
| 10–12 | Two competing systems are juxtaposed; the impulsive and reflective systems then receive individual explanatory diagrams. This is a strong concept-first progression from contrast to components. Portraits of public figures are illustrative associations, not evidence about those individuals. The conceptual diagram should retain explanatory arrows, legible labels and a consistent visual grammar. |
| 13–14 | Black pause before the original published framework, allowing a quiet return to the theoretical source. |
| 15–20 | Five consecutive visual frames tell a humorous temptation story with stable scene composition, followed by a black pause. The changing action expresses the mechanism without dense text. In a static or accessible handout, add a succinct caption or speaker note; avoid needing unseen motion or audio to understand the key point. |
| 21–23 | Original paired interaction plots, source article and a second empirical figure demonstrate the theoretical pattern. Separate source identification from evidence and preserve axes, condition labels, uncertainty if present, and citation. |
| 24–28 | Another black pause, related paper, original decision-tree synthesis of moral self-regulation, subsequent article, and final integrated model with iceberg metaphor/environment-feedback connection. Complex integrative figures benefit from first unpacking their components (10–12). The final diagram is a composite of metaphor and theoretical elements; distinguish adaptation and original synthesis. |

This example substantially strengthens the earlier observation about **visual storytelling before theoretical exposition**. It deliberately uses some nearly wordless slides to support oral discussion and then scientific evidence. Its visual rhythm is cinematic in places. Full-bleed art, black pauses, public-figure images and humor are optional and presentation-specific, not new universal style defaults. The paper-title cover suits a seminar on a specific article, but for a standalone talk use the current personal-title-page default.

### Doctoral project defence (2021; 55 slides)

| Slides | Observation |
| --- | --- |
| 1–6 | White centered identification cover with thesis-project title/name/date; a named conceptual hook illustrated by a photograph, a separate Buddhist illustration, a centered overarching research question, distinction between situational/chronic accessibility, then the original motivating article. Strong separation of cover, hook, conceptual problem and source. |
| 7–10 | Centered Article 1 division with research question; annotated side-by-side manipulation example (8); dedicated numbered questions and hypotheses (9–10). Distinguish the actual research title from a rhetorical title. |
| 11–16 | Named measurement scales with response anchors and representative items, followed by actual implicit-task, working-memory and aggression-task screens. A repeated measurement layout makes different instruments comparable and shows what participants actually did. |
| 17–21 | Power-analysis slide, full-slide violin plot and three comparable moderation graphs. Models and uncertainty bands carry the evidence; null results retain a visible place. Avoid treating significance stars or absence of significance as the complete interpretation. |
| 22–24 | Quiet Article 2 question/divider, then scientific and social relevance on distinct slides. This keeps rationale separate from details and from forecasts. |
| 25–31 | Meditation and reflection groups have closely matching slides (25, 28), followed by details on instructor, audio/text content and waitlist. A compact aligned comparison can communicate common and differing components more efficiently when delivery time matters. |
| 32–36 | Original source article, three question/hypothesis slides and a dedicated graphical prediction. Distinguish a hypothetical line chart from observed data visibly. |
| 37–44 | Original Hofmann paper/framework, empirical example, additional questions, adapted moderation diagram, schematic comparison and expected trajectories. Moves from theory to an operational test and prediction. Repeated visual motifs from the 2019 seminar support continuity across projects. |
| 45–53 | Power calculation, sample items with response anchors, picture-based measure, helping/compassion scales, task screen, subjective fatigue, memory prompt and actual donation screen. The audience sees the instruments instead of only hearing their names. Detail is appropriate to a doctoral methods committee but may be too much for a public talk. |
| 54–55 | Synthesis by study and implications, then a large centered Questions slide. In a proposal the implications are prospective, not established findings. |

The deck relies mostly on black text on white, centered dividers, actual task screens, simple contrast and graph-led evidence. Formatting is intentionally functional; some text and task captions are dense. Distinguish the proposed questions and predicted plots from preliminary observed results. The 2024 deck reuses much of this material, so do not count shared slides as independent preference evidence.

### Doctoral thesis defence (2024; 146 slides)

| Slides | Observation |
| --- | --- |
| 1–3 | French and English versions of a cover with contextual photo and translucent text area, then one centered overarching research question. Bilingual identification is purposeful for this defence. Keep a restrained metadata hierarchy; the photo is optional and contrast must remain strong. |
| 4–9 | Motivating article, annotated manipulation comparison, Article 1 question/divider, published paper and open-science resource links, conceptual hypothesis illustration, then explicitly indicated expected interaction plot. Clear progression from source and operational example to question/prediction. Label open-science links accessibly, and retain illustration provenance where relevant. |
| 10–13 | Repeated game interface frames show successive states with stable positions and focal color change, followed by spare outcome/audio cue. This is an excellent research-specific example of a controlled visual sequence. In static or non-audio exports retain a description of the outcome; color alone should not carry state. |
| 14–18 | Dedicated violin and moderation graphs, replication tables from two preregistered studies, concise conclusions including null results, then a black pause. Evidence takes priority over decorative titles. A quiet transition is optional, not a mandatory blank slide. |
| 19–24 | Article 2 question/divider, method plus contextual photo, high-information aligned comparison of three intervention groups, reading references, portraits and roles of intervention hosts, multi-year timeline. This is the mature, compressed version of the 2021 intervention description (25–31). The table supports direct comparison of matched activities and sample sizes. |
| 25–30 | Explicitly labeled predicted trajectory followed by four observed outcome trajectories with mostly stable treatment colors/markers and uncertainty, then a more differentiated subgroup trajectory chart. Strong pattern: show prediction first, then observed evidence in a consistent visual language. Do not imply identical units or axes when outcomes differ. |
| 31–36 | Actual memory prompt and paired violin results, actual donation task and distributions by location/charity/group, ending with selected qualitative excerpts alongside the quantitative plot. Original task screens establish what was measured; quotations complement rather than substitute for statistical evidence. |
| 37–40 | Reflection prompt with diverging word cloud, textual excerpts with selective highlighting, qualified Article 2 Part 1 conclusion, then candidate-journal table. Topic/emotion colors are contextual; a word cloud is illustrative and cannot by itself establish frequency or causal mechanisms. Journal decision table belongs to this defence context. |
| 41–47 | Quiet Part 2 divider; simplified moderation diagram derived from theory, actual cognitive-task screen, schematic predictions, observed side-by-side interaction plots with uncertainty, Part 2 conclusion and general conclusion integrating both articles. The recurring sequence is mechanism → task → expectation → evidence → qualified synthesis. |
| 48–50 | Collaborator photographs and funder logos, revisited reflection excerpts, then prominent Questions slide. The return to original qualitative material supports discussion; acknowledgement layout is event-specific. |
| 51–56 | Discussion of conceptual scope, aligned four-category table, full questionnaire items, attrition comparison table and survival plot. These are backup reference/detail slides after Q&A rather than the core narrative. |
| 57–61 | Contrast of per-protocol/intent-to-treat approaches, threshold histograms, paired completion comparisons, CACE definition. The comparison is useful when explicit estimands and limitations remain visible. Do not convert methodology-specific checkmarks into a general claim that one approach is intrinsically preferable. |
| 62–67 | Six aligned forest-plot-like sensitivity illustrations/reporting views with common timepoint, horizontal confidence intervals, estimate columns and reference line. Excellent case for a stable evidence layout repeated across different outcomes; preserve scale differences where genuine, and use readable effect labels. |
| 68–70 | Supplementary grouped percentage charts on meditation practice and duration. Bars are appropriate for categorical proportions; many colors/long legend labels should not obscure a simple comparison. |
| 71–75 | Prior validation, outlier handling, moderation-effect assumptions, literature benchmark table, multiplicity rationale. Bold and italic terms emphasize exact methodology. Dense detail is useful as a defence reference, not as the main talk's typography baseline. |
| 76–85 | Blog excerpts, scientific discussion screenshots, source articles and highlighted quotations, dense methodological example, and final justification of contrast choices. Preserve attribution and distinguish expert discussion from peer-reviewed evidence; use selective cropped excerpts instead of tiny screenshots when for live projection. |
| 86–93 | Black FIN slide, explicit supplementary-material divider, categorized measures, timepoint-based tasks, accessibility distinction, four motivating factors and two-article comparison. Multiple ending/appendix layers are useful in a defence archive but unnecessary for a short talk. |
| 94–97 | Recruitment artifact, participant-flow diagram, reproducible analysis output and demographics table. The complete research provenance is valuable as backup; in a main presentation simplify the flow and keep key counts readable. |
| 98–104 | Additional null-result panels, paired affect distributions, moderated relationship plot, subgroup trajectories, detailed charity familiarity distribution, scatterplot and grouped violins. Dedicated graphical slides preserve evidence without overwhelming the main sequence. Dense charity names and labels are better treated as reference detail or selectively zoomed. |
| 105–112 | Earlier adapted prediction figure, alternative predicted/observed comparison, paired outcome trajectories and survival curve. Preserve original labels and identify predictions explicitly. The older group-color mapping (e.g., 106) differs from the main 2024 mapping (25–29, 108–111); a revised deck should harmonize or clearly label mappings. This is a concrete style QA opportunity. |
| 113–119 | Full reflection excerpts, uncropped cover photograph, task documentation, source tables with highlighted rows, study-level sample and measure details. The main deck can cite the source while the appendix preserves the full artifact. Do not expose private or extraneous information in public copies. |
| 120–123 | Consistent study-specific power/sample slides followed by detailed demographics. Repeated headings and information order help committee members find answers. |
| 124–130 | Exemplars of self-report scales, implicit and memory task screenshots, moderation plot and prior article. Much of this reprises 2021, evidence of continuity and reuse rather than a new independent style observation. |
| 131–139 | Original research questions/hypotheses, article excerpt, theoretical framework, empirical example, two additional hypothesis slides and power analysis. Archival detail and a retrieval-oriented organization are appropriate in defence backup material. |
| 140–146 | Measures of normative beliefs, explicit attitudes, helping, compassion, actual task instructions, task screen and subjective fatigue items. Preserve response anchors and representative items where relevant, but provide full instructions in notes/appendix rather than shrinking text for a main talk. |

This is a particularly valuable reference for the distinction between a **live scientific narrative and a deep defence archive**. The first 50 slides are organized around a small number of central questions and research findings, followed by extensive material available for specific questions. The base is very plain white with restrained black typography; group colors and graphics provide most of the visual interest. More elaborate photo covers, diagrams, screenshots, word clouds, statistical tables and black pauses all have specific functions. The later dense material is not evidence that the main classroom deck should be dense.

### What the three additional references change or reinforce

| Pattern | New evidence and comparison with earlier corpus | Status |
| --- | --- | --- |
| Title page is separate from intellectual opening | 2021 1–5; 2024 1–3 confirm NYU 1–2, Mind Lab 1–2 and Émilie. 2019 uses the article as an identification slide, consistent with BEM as a paper critique. | Keep current default; scholarly-article opening and bilingual alternate covers are contextual exceptions. |
| Visual storytelling and silent space | 2019 3–9 and 15–19, 2021 2–4, 2024 10–13, compare BEM demonstrations, SELF photo opening, NYU opening image and moral dilemmas. | Stronger than earlier audit: purposeful nearly wordless images or sequential frames are a valid archetype, supported by oral narration, alt text or notes. No arbitrary full-bleed filler. |
| Concept → process or mechanism → evidence → synthesis | 2019 10–14/21–28; 2021 37–44; 2024 42–47, compare Moral 12–31 and Fiction synthesis. | Reinforce concept-first, with explicit graphical hypotheses before actual findings where useful. |
| Controlled comparisons and stable colors/geometry | 2021 18–21/25–31; 2024 10–13/21/25–29/62–67, compare ISH 16–18, BEM experiment series, Moral scenarios. | Strong recurring preference. Treat category color/marker mapping as an explicit rule within a deck. Distinct metrics may require different scales with clear labels. |
| Show the actual instrument or intervention | 2021 11–16/46–53, 2024 5/10–13/31/33/43/124–128/140–146, compare BEM stimuli and NYU screenshots. | Add an optional measurement/task exemplar: representative item and scale anchors, screenshot, or brief worked trial; label schematic vs actual and keep full details in appendix. |
| Present theoretical predictions visually, then contrast with observations | 2021 36/42–44 and 2024 9/25–29/42–45/105–111; related to ISH paired study graphs and earlier evidence-first proposals. | High-value addition for scientific talks. Visually distinguish prediction, data and adaptation; use the same group mapping and meaningful scale/units only when scientifically comparable. |
| Main narrative plus navigable backup archive | 2024 1–50 vs 51–146, with explicit end/supplement break (86–87); Moral 32–41 and Fiction supplemental evidence already support this. | Promote as optional research-defence pattern. Include chapter/appendix navigation and meaningful slide headings; avoid forcing a long appendix on a short talk. |
| Plain, evidence-first composition is longstanding | 2021/2024 white canvas and black sans text, 2019 original papers/figures, compare ISH, BEM, NYU, conference talks. | Supports format-independent restraint. Ivory, serif and sage/gold remain current defaults chosen for the recent system, not universal requirements inferred from historical decks. |

### Targeted follow-up proposals (building on the earlier audit)

1. **Add a visual hypothesis → observed evidence pair.** Use an explicitly labeled schematic prediction and a separate result slide, with stable categorical mapping, clear axis units, and uncertainty if relevant. Test the pair in the existing Quarto showcase before adding a new layout class. It adds a distinct scientific communication pattern beyond generic chart-first design.
2. **Add a measurement/demo example.** Use a representative questionnaire item, stimulus or controlled screenshot and the relevant response anchors or action. For a sequence, preserve geometry and change only the relevant state. This is useful for scientific and teaching presentations, not mandatory everywhere.
3. **Formalize a two-level scientific narrative.** Present a coherent main sequence (question, method, prediction, evidence, qualified conclusion), then an optional labeled, navigable supplement with full questionnaires, robustness checks, statistical tables and original excerpts. Main results and limitations necessary to interpret them must remain in the main narrative. The 2024 defence demonstrates this more strongly than any earlier reference.
4. **Add a semantic-color consistency QA check.** A category must keep its color and marker across plots and diagrams that are meant to be comparable; label any deliberate change. Prefer redundant encodings, readable legends and contrast. Avoid using colors as decoration or as a substitute for significance/effect interpretation.
5. **Keep the nearly wordless visual opening available.** When an image sequence or thought experiment actually makes the central idea intuitive, use purpose-driven imagery with spoken explanation/notes. Do not require imagery, silent slides or video for every presentation; verify media and transitions in the native presentation renderer for live delivery.

These proposals augment the six earlier proposals rather than replace them. The strongest evidence is the repeated intellectual structure across different generations of tools and purposes. The 2019, 2021 and 2024 decks share material and constitute a related research trajectory, not three independent votes for an identical visual rule. No changes to the style implementation, template, showcase or source PowerPoints were made in this observational pass.