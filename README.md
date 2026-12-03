# Field Mapper: contour map with features (Power BI custom visual)

A Power BI custom visual that draws interpolated formation-top contours from well data, with map features on top: faults, pipelines, facilities, well pads and no-go zones. All layers come from a single table.

## Repo description (for GitHub)

> Power BI custom visual: contour map of well tops with features (faults, pipelines, facilities, pads, no-go zones) driven from table data.

## Features

- **Contour maps** from well values (`Z`), interpolated with inverse distance weighting and drawn as filled contours with a colour ramp.
- **Formation top contours** from `TopDepth` picks, grouped by `Formation`.
- **Well markers and labels** for every well, with an optional label size and colour.
- **Map features** from the same table:
  - **Faults and pipelines** as lines, with per-feature colour, width and dash style.
  - **Facilities** as points, with per-feature colour and marker size.
  - **Well pads and no-go zones** as polygons, filled solid, hatched or outline only.
- **Per-feature styling from data:** `Shapetype` sets the geometry, `Shapecolor` sets the colour and `Shapesize` sets the size, so each feature can look different without any format-pane setting.
- **Format-pane defaults** for every feature setting, used when the data leaves a value blank.
- **Single-table binding:** wells, tops and features all come from one table, so there are no relationships to manage.
- **Map furniture:** axes, grid, north arrow and scale bar.

## What the visual draws

| Layer | Source rows | Drawn as |
|---|---|---|
| Contours | Wells (`X`, `Y`, `Z`) and formation tops (`TopDepth`, `Formation`) | Filled IDW contours |
| Features | Rows with a `FeatureName` | Polygons, polylines or points |
| Wells | Rows with `X`, `Y`, `Z`, `WellName` and no `FeatureName` | Star markers and labels |

Feature rows are never used for well or top interpolation.

## Data layout

One table, bound once to the visual. Each row is either a well or a feature vertex.

| Column | Role | Used by | Notes |
|---|---|---|---|
| `X`, `Y` | Measure | Wells | Well coordinates |
| `Z` | Measure | Wells | Value to interpolate |
| `WellName` | Grouping | Wells | Well label |
| `TopDepth`, `Formation` | Measure, Grouping | Tops | Formation picks |
| `FeatureName` | Grouping | Features | Unique per feature. Vertices share it. |
| `FeaturePointNo` | Grouping | Features | Vertex order within a feature |
| `FeatureX`, `FeatureY` | Measure | Features | Feature coordinates, separate from the well `X` and `Y` |
| `Shapetype` | Grouping | Features | `Point`, `Line` or `Polygon`. Blank: inferred from vertex count. |
| `Shapecolor` | Grouping | Features | Any CSS colour, such as `#d62728`. Invalid or blank falls back to the default colour. |
| `Shapesize` | Measure | Features | Point marker size or line/outline width in px. Blank falls back to the format pane. |

Each row fills only the coordinate pair that applies to it. Well rows leave `FeatureX`/`FeatureY` blank, and feature rows leave `X`/`Y` blank.

### Combining several tables

Power BI binds one table per visual. Combine separate tables with Power Query **Append**, not a relationship or a constant key. A constant key is not unique, so the wells rows can drop out of the visual.

## Format pane

- **Features card:** show or hide features, polygon fill (Solid, Hatch, Outline only), fill opacity, line width, line style, point shape and size, default colour, feature name labels, label size.
- **Contours, Wells, Tops, Layout, Legend, Map size:** unchanged from the original visual.

## Building

```bash
npm install
npx pbiviz package
```

Copy `src/visual.ts`, `src/settings.ts` and `capabilities.json` over the matching files in the original project before building.

## Limitations

- At least 3 wells are needed to draw the contours. A features-only map shows a message instead.
- Feature names are not listed in the legend.
- Clicking a feature does not cross-filter other visuals.
- Each vertex is one row, so large feature sets can hit Power BI's row limit.
- The per-type format cards (one card for each detected type) are not built yet.
- Feature layers are not tested in Power BI Desktop yet. Only the TypeScript build and the parser were checked.

## Status

- Type check passes (`tsc --noEmit`).
- The feature parser was tested against sample data, including blank and invalid values for `Shapesize` and `Shapecolor`.
- Not yet tested: rendering in Power BI Desktop, and the empty-state message.
