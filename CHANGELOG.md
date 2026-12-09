# Changelog

All notable changes to Fude are documented in this file.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and Fude follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.9.0] - 2026-12-09

### Added

- `Fude.parliament/2`: a dot for each seat in rows of half circles, each
  party a wedge in its order from left to right; `majority` draws where a
  majority is reached; the tooltip gives a party's seats, share and how
  far it is from a majority, and the keyboard goes party by party.
- `labels: :series` on stacked bars writes each segment's series name in
  it, where it fits.
- `change: true` on a text column writes changes with their signs, in
  `--fude-up` and `--fude-down`.
- An annotation `:line` with an `x` and a category of `y` (or the other
  way round) crosses that category's band only: a majority on one bar.
- A choropleth's `shade`: each region's color lighter as a number is less
  (a party's color by its lead), with a ramp in the legend.
- A map's `outline` (the frames of its insets, a globe's edge) is drawn.
- `mix dev` has an election page.

- Six kinds of chart:
  - `Fude.timeline/2`: a bar for each task from its start (`x`) to its
    end (`x2`), on an axis of times or numbers; its tooltip gives the
    span and how many days.
  - `Fude.boxplot/2`: the server works out each category's quartiles,
    median and whiskers (Tukey's 1.5 boxes) from the rows; the values
    beyond them are points (`outliers: false` leaves them out).
  - `Fude.candlestick/2`: `open`, `high`, `low` and `close` for each `x`,
    green when it closed higher and red when lower.
  - `Fude.treemap/2`: squarified tiles as large as their `value`, laid out
    in the browser; a `color` keeps its tiles together.
  - `Fude.radar/2`: a spoke for each category, a shape for each series.
  - `Fude.radial_bar/2`: a ring for each category, its arc its value of
    `max`.

  Each has its tooltip, keyboard navigation, data table (a box plot's five
  numbers and count, a timeline's start and end, a candle's four prices)
  and a place in the gallery of `mix dev`.

- A chart's long columns are sent packed (`Fude.Wire`): a time series'
  days as steps of a day from the first, numbers of a few decimals as
  whole steps; the browser unpacks them. A column is packed only when
  that is much smaller and unpacking gives back the very same numbers,
  checked as it is packed; the rest go as before. 4 series of 1,000 days
  go from 87.9 KB to 35.4 KB, in the page and in each render that
  changes them (and in `Fude.Live.append`). `Fude.Test` reads packed
  charts as before. The live guide shows `compress: true` on the socket.

- Editorial defaults (#10): charts are set as a graphics desk sets them.
  - **Labels on the marks, where they fit**, with no option (`labels:
    true` all, `false` none): values at the ends of bars, compact where
    the full ones do not fit; a stack's total at its end and its
    segments' values inside them; horizontal bars with their values and
    no value axis; a pie's or a donut's slices named with their shares,
    inside or outside, and a donut's total in its hole; a heatmap's
    values in its cells. `labels: true` on a line adds its last value.
    Labels with no format are compact from 100,000.
  - **Legends only where labels cannot name the series**: lines named at
    their ends, and small pies, keep a legend out of sight that the
    keyboard still reaches; a click on a line's name hides it. A legend
    reads in the order of the marks.
  - **`highlight` on a color**: the series that matter keep their colors,
    the others are gray (`--fude-context`). In specs as `"highlight"`.
  - **Type**: a title that reads first (1.25em), a dek, quiet notes; each
    a custom property, set for the chart's own width with container
    queries. The unit of a value axis on its top tick only.
  - **Marks**: bars stand apart in their bands; a line's points that
    crowd (a narrow panel) are left out; callouts and the words of rules
    go where they cover the least of the data.
  - A hint in the browser's console for a line chart of more than five
    series: small multiples, or a highlight.
  - `mix dev` has a newsroom page: each kind as a newsroom would publish
    it. The README compares it with Vega-Lite.
- The data table is written by the hook from the chart's config, when it
  is first opened (#4): a chart's HTML no longer carries its data twice.
  A scatter of 1,000 points goes from 89.6 KB of HTML to 28.7 KB. The
  table of a streamed chart now has its new rows. Small multiples keep
  the server's table.

- Brushing (#13): `brush: :zoom` or `brush: :select` on a chart. A drag
  across the x axis (a long press, then a drag, on a phone; Shift and the
  arrows on the keyboard) chooses a range, snapped to whole units of a
  time, written as it is dragged ("Mar – May 2026"). `:zoom` zooms the
  chart in place, with a Reset zoom button, a double click and Escape to
  go back; `:select` sends the server `"fude:brush"` with the range, and
  `Fude.Live.brush_range/1` reads it as dates or numbers. The panels of
  small multiples brush together. In specs as `"brush"`. See the Live
  guide, "Brushing a range".

- Linked hover (#14): `<.chart link="months">`. Charts of the same `link`
  show the place hovered on one (or moved to with the keyboard) together:
  a crosshair with each line's value, or the bars there brought forward,
  with the tooltip only on the hovered chart. Times match within the
  coarser of the two axes' units, categories by their names. In the
  browser only. See the Live guide, "Linked hover".

- Dumbbells: `connect: true` on a scatter or a bubble joins the points of
  each category with a line under them (a before and an after, two
  parsers on a benchmark), across a category on `y` or on `x`. See the
  Charts guide, "Points joined in each category".
- `labels: true` on a scatter or a bubble writes each point's value by
  it; with `connect`, the least of a category below its point and the
  greatest above. A label that would cover another is left out.
- A text layer with a category on `y` and no `x` is a column at the right
  of the plot, under its title, beside each category: a speedup beside a
  dumbbell, a count beside bars.
- `suffix` on a channel: words after every value, on its axis, its labels
  and its tooltip (`suffix: "×"`, `suffix: "/s"`), in specs as `"suffix"`.
- The format `:decimal_bytes`: bytes in steps of 1,000, so that the ticks
  of a log scale are round (10 MB, 100 MB, 1 GB). `:bytes` takes `digits`.

### Fixed

- A line or an area over categories goes through them in their order, the
  rows' or the channel's sort. It sorted its rows by x first, so text such as
  "Dec 2025", "Jan 2026" came out alphabetically and the line went from
  "Dec 2025" to "Feb 2026".
- Several text columns stood on one another; they stand side by side, in
  the order of their layers.
- Bars colored by their own categories were stacks of one segment: each
  value was written twice (inside and at the end), and a legend repeated
  the axis. They are bars, each value once, with no legend.
- A stack of 100% wrote each raw value as a percent ("8,300%") at each
  segment's end, and totals of "100%" and "180%". Each segment has its
  share inside it, where it fits.
- A bubble map of many small regions (municipalities, counties) was one
  mass of circles: its circles now cover about an eighth of the map, at
  most an eighteenth of the stage as before.
- A map's warning of regions not on it came at every render, and said
  "1 regions"; it comes once, and says "1 region".
- A map's data table had no column of its regions.
- `assets/scripts/maps.mjs` turns round polygons wound the other way (as
  much GeoJSON has them), which drew each region as a square over the map.

- Labels drew only on bars: `labels` on a pie, a donut, a heatmap, a
  line or an area did nothing (#10).
- A text layer drew nothing in the browser.
- A log scale with a `domain` of its own widened it to whole powers of
  ten; it keeps it now, as a linear scale does, with the powers of ten
  inside it as its ticks.

## [0.8.0] - 2026-10-25

### Added

- `Fude.Export`, and `Fude.to_markdown/2`, `Fude.to_text/2` and
  `Fude.to_html/2`: a chart outside the browser, written on the server
  from the chart (or a spec) and its data. Its title, subtitle, notes,
  caption and source, and its data as the page's table has it (a single
  number as its label and value), as Markdown, as text with tabs, or as
  HTML with a table. `Fude.Export.render/3` takes the format as Kotoba's
  embeds give it, so a chart embedded in a document is its table in the
  document's Markdown and text, not only its title.

## [0.7.0] - 2026-10-24

### Added

- The Sumi theme follows Sumi's seven themes and their accents: the
  sequential ramp is the theme's accent (`--fude-sequential: accent`, a
  ramp from the surface through the accent to the text), and a series of
  the accent's hue is orange instead. `mix dev` shows the gallery in each
  (`?sumi=smoke`). See the Theming guide.
- `selected` on `<.chart>`: the marks that stand out, the others faded,
  by their values by channel as `select` sends them (`%{"x" => "North"}`).
  The chart draws again in place when only the selection changes. See the
  Live guide, "Clicks on marks".

### Fixed

- The Sumi theme gave Sumi's dark themes other than Ink the light palette,
  and Sumi's light themes other than Paper the dark one on a system in
  dark mode. Its sequential ramp was blade's in every theme.

## [0.6.1] - 2026-10-24

### Fixed

- The hook reads `phx-target` each time it sends an event, so a chart
  that a render of the LiveView gives a target after it mounted sends to
  it (it sent to the LiveView).

## [0.6.0] - 2026-10-24

A click on a mark sends its values: `select` on `<.chart>`.

### Added

- `select` on `<.chart>`: the event a click on a mark sends, or Enter on
  the mark the keyboard is on, with the chart's `id` and the mark's
  values by channel as the data has them (a category's name, a time's ISO
  text, a number). On a line chart's crosshair, the `x`. It goes where
  `phx-target` says. See the Live guide, "Clicks on marks".

## [0.5.0] - 2026-10-24

A number's history under it: a `spark` channel for `number` and `trend`.

### Added

- A `spark` channel for `number` and `trend`: the number's history as a
  small line under it, its value's field by the spark's (a time, in its
  order), ending on its last point, the number itself. Drawn on the
  server, as the number is; in the first color of the series, as high as
  `--fude-spark-height`. In a spec, `"spark"` on the layer's channels. See
  the Charts guide.

## [0.4.0] - 2026-10-24

A chart that fills its box, as a dashboard's card, and draws again as the
box is resized.

### Added

- `height={:fill}`: a chart takes the height its box gives it, as a
  dashboard's card, and draws again when the box changes height, as it
  does when it changes width. At least 120 pixels. See the Charts guide.

## [0.3.0] - 2026-10-24

A chart's data in the plot's place, and a chart's Data that stays open as
the LiveView renders it.

### Added

- `table={:swap}`: a chart's data in its place, at its size, behind a
  **Data** button; the table scrolls in the plot's box, its header stays.
  For a box of a fixed size, as a dashboard's card, which the table below
  stretched. `table` takes `true` (or `:below`, the default), `:swap` or
  `false`. See the Charts guide.

### Fixed

- A chart's Data, opened, closed again when the LiveView rendered the
  chart again: its new data, or the page around it (Lotus Web's dashboard
  selects a card on the click that opens it). It stays as the person left
  it.

## [0.2.0] - 2026-10-23

Richer tooltips, a right axis, color schemes, funnels and sparklines of
their own, and digits on a channel; stacks in the order of their series,
and tooltip fields shown.

### Fixed

- A bubble map colored by a category drew every circle in one color, with
  no legend (#18): a value channel of text (a map's or a heatmap's color)
  was summed as if it were a number. It now groups the rows, as a
  scatter's color does; a color of numbers is still summed. From a
  `Fude.query/2`, the schema's type of the field says which.

- The fields of a `tooltip` channel never reached the tooltip (#17): only
  their titles went to the browser, and it did not show them. Their
  values now go with each mark (aggregated where a mark groups rows: by
  the field's own aggregate, a sum of numbers, or the first value; times
  as times), and the tooltip shows them after the chart's own values, on
  a hovered mark and for each series on a crosshair. A chart from a
  `Fude.query/2` with tooltip fields reads them with its data, rather
  than aggregating in the database.
- Stacked bars and areas stacked their series in the order of the rows,
  so rows ordered by x only (a query `ORDER BY month`) gave each stack its
  own order: the bands of an area crossed and swapped from one x to the
  next. Each stack is now in the order of the series, as the legend has
  them (first seen, or the color channel's `sort`).

### Changed

- `format: :number` writes a value's decimals up to 2, under 1 too
  (0.125 was 0.125, is 0.13), so that money reads naturally.

### Added

- Richer tooltips (#15), from data the browser already has: in the
  `tooltip` list, `change: true` (the change from the series' point
  before, "▲ 12.4% vs February 2026"), `share: true` (of its stack, "34%
  of March", or of the total; the default on stacked marks), `rank: true`
  ("#2 of 14"), and `history: true` (a small line of the series, with the
  hovered mark). Each on a hovered mark, and for each series on a
  crosshair; a history on a hovered mark. The tooltip's layout: names on
  the left that wrap, values on the right in tabular figures, and what it
  adds under its value. In a spec, a map at the end of `"tooltip"`.
- Motion (#16): when the order of bars changes, each slides to its new
  place with its name and its value; bars that leave shrink back to the
  baseline. `animate: false` or `animate: [duration: ms]` on a chart (and
  `animate` on `<.chart>`, over it); reduced motion still wins. `frame` on
  a chart writes a sequence's label large in the plot's corner, for a race
  of bars. In a spec, `"animate"` and `"frame"`.

- A color scheme for a chart (#7): `scheme` on a `color` channel, by
  name, each in light and dark and readable with the common colour vision
  deficiencies: sequential `:blue` (the default), `:green`, `:orange`,
  `:purple`, `:gray`, `:viridis`; diverging `:red_blue` and `:red_green`,
  through a neutral at `mid` (0 unless given); categorical
  `:categorical` (the default) and `:okabe_ito`. Or a list of colors: a
  ramp for numbers, a color for each category. Each named scheme is a
  custom property (`--fude-scheme-green`). In a spec, `"scheme"` and
  `"mid"` on the channel; saved specs keep their colors.
- Funnels (#8): `color` (`color: :stage` a color for each stage, with no
  legend), `step: true` (each stage lighter than the one before), and
  `labels: :inside | :outside | false` (`:outside` as before); a label
  inside a bar too narrow for it goes outside, and one inside takes the
  text color that reads on its bar.
- Sparklines (#9): `area: true` (a fill under the line, fading down),
  `points: :last | :extremes`, and `value: true` (the last value at the
  end of the line, in y's format). With no height, a sparkline fills the
  height of its box, and is 48 pixels in a box with none.
- The SVG export draws gradients.
- `digits` on a channel: how many decimals `:number`, `:compact`,
  `:percent` and currencies write, from 0 to 20
  (`value: [field: :revenue, format: :number, digits: 0]` writes
  6,893,914). A trend's change takes the digits of its value. Axis ticks
  keep the decimals their step needs. In a spec, `"digits": 0` on the
  channel; nothing changes for saved specs.
- The default of a single value is documented: with no format, exact
  under 100,000 and compact from there.

- The single values (`number`, `trend`, `gauge`, `progress`) fill their
  box, as a tile of a dashboard does, and are centered in it: the number,
  the gauge's arc and the progress bar grow with the box (container
  queries), and the number narrows to fit its width. The box is the
  chart's `height` when it has one. `align: :start` keeps them at the
  start at a fixed size, for a number inline in a page; in a spec,
  `"align": "start"`, and specs without it center.
- A pass on the single values' type: tabular figures, a trend's change as
  a pill tinted by its direction, then its label; a progress's label and
  its share of the goal (`85%`) above a bar with round ends, as thick as
  `--fude-progress-height`.
- A right axis: `y: [field: :revenue, axis: :right]` puts a layer on a y
  scale of its own, drawn on the right of the plot, for two measures of
  other units over each other (bars of orders, a line of revenue):
  - the layers on the left share their scale, those on the right theirs;
  - with no color channel, the right axis's layers take the second color
    of the order, and each axis's title its layers' color;
  - the crosshair's tooltip lists the bars at the pointer with the lines;
  - in a spec, `"axis": "right"` on the channel.

## [0.1.0] - 2026-10-23

### Added

- Charts from one line of Elixir, in `Fude`: `bar/2` (and
  `horizontal: true`), `line/2`, `area/2`, `scatter/2`, `bubble/2`,
  `pie/2`, `donut/2`, `histogram/2`, `heatmap/2`, `waterfall/2`,
  `funnel/2`, `sparkline/2`, `choropleth/2`, `bubble_map/2`, `rule/2`,
  `text/2`, and the single numbers `number/2`, `trend/2`, `gauge/2` and
  `progress/2`; `layers/3` for several over each other.
- Channels as a field, an aggregate (`{:sum, :revenue}`), a unit of time
  (`{:month, :created_at}`) or bins (`{:bin, :total}`), or the full form
  with a type, a sort, a format, a title, a scale and a stack.
- `<.chart>` in `Fude.Components`: the marks on a canvas and the words as
  SVG; a crosshair and one tooltip for every series; a legend that
  highlights and hides; keyboard navigation with announcements; a table
  of the data.
- Charts that move: marks go from where they were to where they are when
  the data changes.
- Words as a graphics desk sets them (`Fude.title/3`): titles,
  subtitles, captions and sources; labels at line ends; value labels;
  category names that wrap or stagger before they thin.
- Notes on the data (`Fude.annotate/3`): labels with a connector, bands
  and lines.
- Small multiples (`Fude.facet/3`): a panel for each value, on shared
  scales, with one legend.
- Maps of the world's countries (Equal Earth) and the US states (Albers
  USA), by code or name, registered by the pages that draw them
  (`registerMap`).
- Data as lists of maps, as a query result (`%{columns, rows}`), or as an
  Ecto query grouped and aggregated in PostgreSQL, MySQL or SQLite
  (`Fude.query/3`).
- `Fude.Spec.dump/1` and `load/1`: a chart as JSON with a version,
  migrated forward, with errors at their path and a suggestion.
- `Fude.Live.append/5` to stream rows into a chart, and
  `Fude.Live.export/3` and `<.chart export>` for SVG and PNG files.
- The rules of ticks, nice domains, bins and units of time, the same on
  the server and in the browser, tested on both with one fixture.
- `Fude.Test`, to read what a chart shows in `Phoenix.LiveViewTest`.
- The Sumi theme (`fude-sumi.css`), dark mode, reduced motion and forced
  colors.
- `Fude.Issho`, with Issho: a chart as a room's shared state, that people
  change with `Fude`'s functions (`Fude.Issho.change/3`) and agents with
  the `read_chart` and `change_chart` tools, refused when a change makes
  it invalid; the people's pointers on its marks, in its data's terms
  (`Fude.Issho.Place`, `<.chart issho>`).
- An `"id"` for a layer and an annotation of a spec.
- `mix fude.install`.

[Unreleased]: https://github.com/hattoriai/fude/compare/v0.9.0...HEAD
[0.9.0]: https://github.com/hattoriai/fude/releases/tag/v0.9.0
[0.8.0]: https://github.com/hattoriai/fude/releases/tag/v0.8.0
[0.7.0]: https://github.com/hattoriai/fude/releases/tag/v0.7.0
[0.6.1]: https://github.com/hattoriai/fude/releases/tag/v0.6.1
[0.6.0]: https://github.com/hattoriai/fude/releases/tag/v0.6.0
[0.5.0]: https://github.com/hattoriai/fude/releases/tag/v0.5.0
[0.4.0]: https://github.com/hattoriai/fude/releases/tag/v0.4.0
[0.3.0]: https://github.com/hattoriai/fude/releases/tag/v0.3.0
[0.2.0]: https://github.com/hattoriai/fude/releases/tag/v0.2.0
[0.1.0]: https://github.com/hattoriai/fude/releases/tag/v0.1.0
