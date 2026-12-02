# Charts and data

## Start with the comparison

Identify the question, unit of observation, measure, units, time range, and source. Inspect missing values, denominators, and transformations before styling. Preserve the supplied values. Distinguish missing data from zero.

If data is absent, ask for it when actual analysis depends on it. For a requested mockup, use clearly labeled synthetic data. Never create numbers, trend lines, targets, or causal claims to make a design feel complete.

Choose an encoding based on the question:

| Question | Useful starting point |
| --- | --- |
| Rank or compare categories | Sorted horizontal bars or dots |
| Follow change through time | Lines or points on an accurate time axis |
| Compare distributions | Histogram, box plot, or individual observations |
| Inspect relationships | Scatterplot, with relevant units |
| Compare parts of a whole | Stacked bars; a simple pie can suit a few distinct parts |
| Compare repeated groups | Small multiples with comparable scales |
| Retrieve exact values | Table, possibly alongside a chart |

Use the simplest encoding that answers the question. Show an actual chart for a requested graph; colored table cells and text bars are not substitutes.

## Preserve the meaning

- Start magnitude bars at zero. A focused line or dot scale can help show change; label its range clearly and retain enough context to avoid exaggeration.
- Use actual elapsed spacing for numeric or time axes. Explain logarithmic scales and axis breaks.
- Compare rates when exposure differs, and retain denominators where they affect interpretation. Aggregate rates from summed numerators and denominators rather than averaging unequal groups.
- Match percentage formatting to stored values. Keep units, rounding, and significant digits consistent with the source.
- Show uncertainty when the analysis supports it. State what an interval means and how it was calculated. Complete operational counts do not automatically justify sampling confidence intervals; distinguish observed variation from inferred uncertainty.
- Preserve outliers, gaps, and inconvenient categories. Document consequential exclusions, smoothing, rebasing, or normalization.

For example, 81/100, 180/200, 47/50, and 19/20 are 81%, 90%, 94%, and 95%. The pooled rate is 327/370, about 88.4%. Show the denominators when comparing these months; the last month contains fewer observations. Four improving observations alone do not establish a durable trend or its cause.

## Give information visual priority

Use a neutral scaffold, restrained gridlines, and a deliberate palette. A single-series chart often needs one data color. Add an accent when it identifies a meaningful selection, threshold, or exception. Keep category colors stable across views.

Use sequential color for ordered magnitude, diverging color around a meaningful midpoint, and categorical colors for distinct groups. Supplement color with labels, position, line style, or shape. Check grayscale and low-contrast viewing.

Use readable labels at the final display or export size. Direct labels often reduce legend scanning; a legend can work better for crowded plots. Keep titles, units, time range, source, and necessary caveats with the chart. A descriptive title is preferable to an unsupported takeaway.

Let marks carry values. Remove decorative perspective, glow, shadows, arbitrary rainbow colors, and interpolated curves that distort or obscure them. A brand's expressive colors can appear in a chart while positions and lengths remain accurate.

## Match the output to its use

Follow the user's format and existing stack. Prefer native editable charts when the host supports them and editability matters. Use standard plotting libraries for scientific or publication figures. For web charts, use scalable graphics and accessible text or an underlying table where practical.

Use interaction when it helps answer a question, such as filtering a cohort, comparing periods, or inspecting observations. A static chart may communicate the answer better. Keep essential labels and conclusions visible without a tooltip.

For dashboards, organize around the decisions: scope and period, main comparison, exceptions, and supporting detail. Add KPI tiles only for distinct measures users need. Give each sparkline a defined measure and period; select gauges only for meaningful bounded quantities.

## Verify data and rendering separately

Recompute plotted aggregates, percentages, category order, domains, and any uncertainty bounds from the source. Check a plotted value against its label and source for each series, plus extrema and transformed values.

Render at the intended size and inspect overlapping labels, clipped legends, crowded ticks, hidden negative values, and missing units. Inspect the exported file itself; an interactive preview does not establish export quality. Keep an editable source or reproducible generation code when requested. Report any unavailable rendering or unverified data rather than implying it was checked.
