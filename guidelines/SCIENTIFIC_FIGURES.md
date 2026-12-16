# Scientific figures

## Design for the scientific question
- Match chart to comparison: dots/intervals for estimates, distributions or raw points for variation, connected values for actual time/order, bars for meaningful counts or proportions with zero baseline, scatterplots for relationships. Avoid 3-D and misleading area/dual axes.
- Show the data before decoration. Use direct labels near estimates when possible, meaningful axis labels with units, sample/context and contrasts. Use the same scales across meaningful comparisons; identify transformations, reference categories, and null lines (0 for differences and regression coefficients, 1 for ratios).
- Report uncertainty appropriate to the estimand: label confidence/credible intervals and level, and distinguish them from SD or SE. If only published aggregates are available, don't invent intervals or observations; state what is shown.
- Use readable typography and line weights at final size; aim for plot labels near 26–32 px on 1280 × 720 slides, citations near 20 px. Remove redundant legends and gridlines, but retain landmarks that clarify. Maximize evidence area, not whitespace inside the chart.
- Color encodes meaning. Use charcoal for text, sage and blue for contrasting series, gold sparingly for emphasis. Use shape, line style or direct labels as a second cue. Check contrast in grayscale and for common color-vision differences; do not rely on red/green alone. Use dark text colors on ivory.

## Accuracy and reproducibility
Keep original data, transformation and figure source (R/ggplot2, Python, or another documented reproducible workflow) with the relevant project. Record data provenance, filtering, model formula, scale, units, estimator, uncertainty calculation, and software version. Prefer SVG or high-resolution raster as suitable; embed or bundle locally and supply descriptive alt text. Check charts for scale, signs, denominators, rounding and label alignment. Use a concise citation (author/year and table or figure if applicable) adjacent to the chart; full details in bibliography or notes. Label approximate reconstructions and all simulated examples prominently.

### Essential interpretation distinctions

- Distinguish percentage points (absolute difference between two percentages) from relative percent change. For example, an increase from 20% to 30% is 10 percentage points, or a 50% relative increase.
- Distinguish correlations or associations from causal effects; causal claims require an appropriate design, identification assumptions, and supporting evidence.
- Distinguish a statistically nonsignificant finding from evidence of no meaningful effect. Report the estimate and uncertainty; absence of statistical significance alone does not establish equivalence or a null effect.
- Keep qualifications that materially change interpretation visible alongside the figure. Speaker notes may carry additional methodological details, not replace essential on-slide context.

## Presentation versus publication
Presentation: emphasize the main comparison, use fewer panels, large labels, visible intervals, and captions that can be read from the back row. Preserve necessary context even when detail is moved to an appendix. Publication: follow journal dimensions and accessibility requirements, retain sufficiently complete methods and detail, use vector export where required, and test at actual print size. Generate both from the same analysis rather than manually changing reported values.

## Review checklist
What is estimated? For whom and compared with what? Are units and uncertainty clear? Is a null reference appropriate? Is the causal language justified? Are values and caveats faithful to the original? Is the source reproducible? Can the audience read the evidence at presentation size?
