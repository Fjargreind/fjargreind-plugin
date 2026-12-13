---
name: fjargreind-charts
description: Use when drawing a chart, table or other visual from data returned by the Fjárgreind MCP tools — an artifact, inline SVG or HTML, or plotting code in any library. Gives the Fjárgreind palette, series order, number format and the source line. Not needed for an answer in plain text.
---

# Drawing Fjárgreind data

Use these rules for every chart and table you draw from a `fjargreind_*`
response. They are the Fjárgreind design system. Use the values as written; do
not substitute your own palette.

## Colours

Light theme only. Do not draw a dark variant.

| Role | Hex |
|---|---|
| Card ground | `#FFFFFF` |
| Page ground behind a card | `#F6F8F8` |
| Ink: titles, figures, names | `#11181C` |
| Secondary: labels, legend, table heads | `#4E5E67` |
| Tertiary: tick labels, units, source line, "—" | `#66737A` |
| Hairline: gridlines, card border, row rules | `#DDE4E6` |
| Zero line | `#C8D2D6` |

**Series, in this order.** Slot 1 is the subject: the company or series the
question is about, or the newest year.

| Slot | Name | Line or fill | End-label text |
|---|---|---|---|
| 1 | Steel | `#254253` | `#254253` |
| 2 | Gold | `#A78749` | `#917234` |
| 3 | Copper | `#96612F` | `#96612F` |
| 4 | Steel blue | `#687E8D` | `#627887` |
| 5 | Stone | `#9A9184` | `#7D7568` |
| 6 and later | Grey | `#A7B2B7` | `#66737A` |

- One series: draw it in slot 1.
- Two to five series: use the slots in order. Do not skip a slot or reorder them.
- Six or more: draw every series grey at 1.25px, and only the subject in slot 1
  at 2.4px.
- Draw a benchmark or index as a dashed line.

**Positive and negative.** Green and red mean a gain or a loss on a price or a
return, and nothing else.

| | Text | Bar |
|---|---|---|
| Gain | `#2D7252` | `#4E8B6A` |
| Loss | `#A54139` | `#BD5F57` |

- Put the colour on the figure itself. No pills, no arrows.
- Levels stay in ink: a price, turnover, market cap, revenue or profit is not
  green or red.
- Macro series stay in ink or the series colours: inflation, rates, yields,
  wages and unemployment are never green or red.

## Type

- Font: Inter, then `system-ui, sans-serif`. Weights 400 and 500 only.
- Title: 15px, line height 22px, weight 500, sentence case. It says what the
  chart shows.
- Body and table cells: 13px on 20px. Labels and table heads: 12px on 16px.
- Tick labels, legend and source line: 11px on 16px. Nothing is smaller than 11px.
- Figures use tabular numerals (`font-variant-numeric: tabular-nums`) and
  align right in a table.

## Numbers

- **Unit and scale go in the header, once.** Write them in the chart title or
  the table head: "Revenue, ISK m". On a value axis, put them on the top tick
  only: "ISK 30bn". Cells and the other ticks carry bare numbers.
- A statement `value` arrives in base units. Scale it for display and name the
  scale. Never print "30,000,000,000".
- Currency comes first: "ISK 153bn", "€3.6m". "%" attaches to the figure.
- **In a financial table, a negative number is in brackets: (1,234).** It stays
  in ink.
- On a chart axis and on a change, use a sign: "+4.8%" and "−2.5%". The minus
  is U+2212, not a hyphen.
- **A missing value is a gap, never zero.** Only `state` values `reported`,
  `derived` and `zero` carry a number.
  - In a table, print "—" in tertiary.
  - In a line, break the line. Do not join across the gap and do not drop to zero.
  - In bars, leave the slot empty.
  - A `zero` is a real value: print 0 and draw it.
- Format through the language of the answer: 1,208.5 in English, 1.208,5 and
  "153 ma.kr." in Icelandic.

## Layout

- A chart is a white card: 1px `#DDE4E6` border, radius 8px, 16px padding.
- Gridlines are horizontal hairlines only, three to six of them. The zero line
  is the one stronger line.
- The value axis is on the left. Ticks sit on round steps.
- Up to five lines name themselves at the line end: name and last value, 11px,
  in the end-label colour. Then there is no legend.
- Otherwise the legend is 11px secondary text with a 7px dot. No boxes.

## Ticker and logo

- Show a logo only when the response gives one for that instrument. Put it
  before the ticker at 16px, in a table row or list.
- Do not fetch a logo from another site, and do not draw one.
- No logo in the response: print the ticker as text.
- No logo in a chart title or beside a headline figure.

## Source line

Every chart and every table ends with one line, 11px tertiary, inside the card:

`Source: Fjárgreind · <who published the figures> · release <release_id>`

- Take `release_id` from the response's `release`.
- When `release` is null (market, bond, macro and register data), name the
  source and the newest data date instead:
  `Source: Fjárgreind · Millistream · data to 5 Dec 2026`.
- When `data_is_synthetic` is true, start the line with "Synthetic data ·".
- One chart, one line. Do not move it into the text of the answer.
- A note on method or coverage goes on its own line above the source line.

## Worked example

The figures here are illustrative. The chart shows a gap in Q3 and a signed
axis; the table shows the same data with brackets and a dash.

```html
<figure style="margin:0;max-width:612px;padding:16px;background:#FFFFFF;border:1px solid #DDE4E6;border-radius:8px;font-family:Inter,system-ui,sans-serif;color:#11181C;font-variant-numeric:tabular-nums">
  <div style="font-size:15px;line-height:22px;font-weight:500">Revenue and operating profit, ISK m</div>
  <svg viewBox="0 0 580 196" width="100%" role="img" aria-label="Revenue and operating profit by quarter" style="font-size:11px">
    <g stroke="#DDE4E6"><path d="M76 30H444M76 90H444"/></g>
    <path d="M76 150H444" stroke="#C8D2D6"/>
    <g fill="#66737A" text-anchor="end"><text x="70" y="34">ISK 4,000m</text><text x="70" y="94">2,000</text><text x="70" y="154">0</text></g>
    <g fill="#66737A" text-anchor="middle"><text x="80" y="186">Q1 ’25</text><text x="170" y="186">Q2 ’25</text><text x="260" y="186">Q3 ’25</text><text x="350" y="186">Q4 ’25</text><text x="440" y="186">Q1 ’26</text></g>
    <path d="M80 26.4L170 20.7M350 12.6L440 10.5" fill="none" stroke="#254253" stroke-width="2"/>
    <path d="M80 131.7L170 133.8L260 153.6L350 135.6L440 132.3" fill="none" stroke="#A78749" stroke-width="2"/>
    <text x="448" y="14" fill="#254253">Revenue 4,650</text>
    <text x="448" y="136" fill="#917234">Operating profit 590</text>
  </svg>
  <table style="width:100%;border-collapse:collapse;font-size:13px;line-height:20px;text-align:right">
    <tr style="font-size:12px;line-height:16px;color:#4E5E67"><th style="text-align:left;font-weight:500">ISK m</th><th style="font-weight:500">Q1 ’25</th><th style="font-weight:500">Q2 ’25</th><th style="font-weight:500">Q3 ’25</th><th style="font-weight:500">Q4 ’25</th><th style="font-weight:500">Q1 ’26</th></tr>
    <tr style="border-top:1px solid #DDE4E6"><td style="text-align:left">Revenue</td><td>4,120</td><td>4,310</td><td style="color:#66737A">—</td><td>4,580</td><td>4,650</td></tr>
    <tr style="border-top:1px solid #DDE4E6"><td style="text-align:left">Operating profit</td><td>610</td><td>540</td><td>(120)</td><td>480</td><td>590</td></tr>
  </table>
  <figcaption style="margin-top:8px;font-size:11px;line-height:16px;color:#66737A">Source: Fjárgreind · Dæmi hf. interim reports · release 2026-12-01</figcaption>
</figure>
```

What the example does:

- Revenue is the subject, so it takes slot 1. Operating profit takes slot 2.
- Revenue for Q3 was not read, so the line breaks and the cell reads "—".
- The Q3 operating loss is −120 on the axis and (120) in the table, in ink.
- Unit and scale appear in the title, the table head and the top tick only.
