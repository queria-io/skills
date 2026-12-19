# Check a chart

Use a browser with layout and `@queria-io/viz` 0.38.0 or later. Run the same Mosaic
spec with the data and fonts you will deliver. Pass the same connection or recorded
answers you use for rendering. An explicit width in the spec overrides the option.
Check the measured width before treating a preview as a narrow layout.

```js
import { inspectSpec } from "@queria-io/viz";

async function check(spec, options, outputWidth) {
  const results = [];
  for (const width of new Set([outputWidth, 354])) {
    for (const theme of ["light", "dark"]) {
      const report = await inspectSpec(spec, { ...options, width, theme });
      results.push({ width, theme, report });
    }
  }
  return results;
}
```

1. Read each report. For `overlap`, use the two labels and the intersection size
   to separate them. For `overflow`, use the excess on each edge to adjust the
   margin, anchor or wrapping. Keep the data, units and meaning intact.
2. Redraw at every size after a change. Check the values and labels against the
   source. A missing render, zero checked labels or a truncated report cannot
   establish a pass. If a problem persists, try a simpler layout or flag it.
3. Look at the exported figure too. The checks measure SVG text boxes. They can
   miss low contrast, hidden marks and text touching bars or lines. For an SVG
   already on the page, use `inspectLabels(svg)` after layout and font loading.
4. Hover or tap a mark and compare its tooltip with the source. If it exposes
   layout coordinates, show the original metric and unit or disable the tip on
   that mark with `tip: false` when the values are already visible.

See the [JavaScript guide](https://docs.queria.io/en/connection/javascript) for rendering options.

## Hand off an editable chart

Save a UTF-8 `.md` file. Use format 2 front matter and fenced SQL and YAML spec
blocks with unique IDs. Each `from` points to a SQL block ID. For example:

````md
---
format: 2
title: "Distance by route"
description: "Kilometers traveled on each route."
datasets: []
---

```sql id=routes
SELECT * FROM (VALUES ('A', 3), ('B', 5)) AS t(route, km)
```

```spec id=distance
plot:
  - mark: barX
    data: {from: routes}
    x: km
    y: route
xLabel: "Distance (km)"
yLabel: "Route"
```
````

Use the actual dataset IDs for catalog queries. For small shareable inputs,
inline the rows in SQL so the reader needs no local files. Check the exported
plot without the surrounding page, caption or tooltip. Can you identify the
series, comparison conditions and units?

Reopen the delivered Markdown in Queria when available. Otherwise parse the
saved front matter and fences, check IDs and references, run the extracted SQL
and render the extracted spec against its results. Compare with the figure.
Change one input in a copy and verify the corresponding mark changes. Fix any
failure in the source file and repeat. Say which path you tested and flag
any static claims that need updating. Local parsing alone cannot confirm Web
compatibility.
