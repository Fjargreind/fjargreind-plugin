---
name: fjargreind-disclosures
description: Use when reading Icelandic disclosure or market data through the Fjárgreind MCP tools and the question needs more than one value — comparing companies or periods, reading a report, or judging whether the data supports a conclusion. Not needed for a single lookup.
---

# Reading Fjárgreind's disclosure data

This skill is about **interpreting** what the tools return. The tools return
data; conclusions are yours, and the responses are built to stop you drawing
one the data does not support.

## Pick the tool by the question

Numbers by company and period: discover, then query. Wording, context, why:
search, then fetch.

- A figure question ("Reitir revenue 2024") starts with `fjargreind_discover`
  (kind `metrics`, or `market_instruments` for prices). It shows where a
  release publishes figures, and `fjargreind_query` answers only there.
  For one company, use three calls and do not page:
  1. Kind `companies` gives the company's `company_id`, its
     `mapping_revision` and its `latest_reports` (the newest filing of each
     `report_kind`).
  2. Kind `metrics` with that `company_id`, and a `statement` such as
     `income_statement`, lists only that company's concepts.
  3. `fjargreind_query` with the `company_id`, a `concept_id` and the
     `mapping_revision` from step 2.
- Kind `coverage` answers only where a release publishes a coverage table;
  elsewhere it says so and points you to kind `families` and `metrics`.
- A wording or reason question ("Why did Reitir change its dividend policy?")
  starts with `fjargreind_search`. Then `fjargreind_fetch` confirms the
  artifact behind a hit. A hit is a short passage. To read around it, fetch
  its `passage_id` with `context` (1 to 5 units either side). To read the
  whole notice in order, fetch its `fields.disclosure_id` with `disclosure_id`
  and page until `population_complete` is `true`. Every page after the
  first sends the `release_id` the first page named.
- When discover shows no figures, `fjargreind_search` may still find the
  passage that states one. Cite that passage, and do not present it as a
  queried value.
- A question that asks for both a figure and its reason uses both routes.
- Structured records a filing states (guidance, dividends, buybacks, insider
  trades, board changes, covenant tests and the other families that kind
  `families` lists) come from `fjargreind_fetch` with `family`, and with
  `company_id` for one company. Records come newest first, so the first page
  holds the latest guidance. Check here before saying a company gave none.
  A search hit's `structured` link to `fjargreind_fetch` names one record:
  pass its `family`, `record_key` and `release_id` unchanged to open that
  record (every version, the latest first) instead of paging its family.
- Ratios, margins, multiples and quarter, year-to-date or twelve-month figures
  across listed companies come from precalc: see "Precalculated metrics" below.

**A single lookup needs none of the rest of this skill.** If someone asks for
one company's revenue in one year, discover where it is published, query it,
and answer. Do not add search, fetch, history or guidance nobody asked about.
The lab that preceded this service found a forced discover-search-fetch
sequence averaged nine calls for a question that needed one.

## Start from the catalogue when the metric matters

`revenue` is a word, not a selection. One issuer's rental revenue and another's
operating revenue both answer to it and are not comparable.

For disclosure metrics, call `fjargreind_discover` with `kind: "metrics"` and read the `definition`. For a
computed concept the definition **is** its formula — read the operands before
treating it as a measurement.

A statement figure's `value` is the mapped value: the printed figure scaled to
base units (ISK, not ISK million). Its first `evidence` entry is the printed
figure itself: `printed`, `raw_value` and `source_unit`, with the row and column
labels, the filing, the page and the box. Quote the printed figure when you
cite it. When a later filing restated the period, the other filings' values
follow as `competing` evidence, marked `restated`; report them, do not average
them. Statement figures are never derived: a fourth quarter no filing prints
is a gap there, not the year less nine months. Derived figures live only in
precalc, labelled as such.

## Precalculated metrics

Precalc (`fjargreind_discover` kind `precalc_metrics`, then `fjargreind_query`
dataset `precalc_values`) holds Fjárgreind's computed figures: margins,
returns, leverage, multiples, growth, and quarter, year-to-date and
twelve-month amounts. One call returns every concept for up to 15 companies,
so do not ask one concept at a time.

- **Discover first.** The catalogue lists only concepts with a value, with
  each concept's `definition`. With `company_id`, it lists only that company's
  concepts. A concept the catalogue does not list is refused by name, not
  answered with nothing.
- **`period_kind`** is one of `fy`, `ttm`, `quarter`, `ytd`, `instant` or
  `none`. `fiscal_label` says which period a row is ("Q3 2026", "9M to
  2026-09-30").
- **`value_scale: "fraction"`** marks a `percent` concept stored as a fraction:
  0.642 is 64.2%.
- **`origin`** says whether the row is the printed figure or derived from
  printed ones, and `recipe` says how. `inputs` points back to what it was
  read from: each `observation_id`, `report_id` and period, with `adjusted:
  true` where a printed figure was adjusted. Before quoting a derived figure
  in place of a printed one, compare the two; when they differ, the filing's
  printed figure is the company's own.
- **Basis is part of the concept.** `ebitda` and `operating_profit` are as
  printed; their adjusted variants are separate concepts (for example
  `ebitda_excl_disposal_gains`). A company's headline "adjusted" figure may
  not equal any precalc concept. Say which basis you report.

## Read `coverage` before you conclude

Every response carries a `coverage` block, and it is the difference between
"there is none" and "we do not have it".

- `population_complete: null` means unknown. It is the honest answer for any
  ranked search, and you cannot upgrade it by looking harder.
- `exhaustive: false` is on every search result. An empty search says nothing
  about the market — only about the coverage that was searched.
- A `missing` outcome with `reason: "no_coverage"` means nothing claims to
  cover the selection. That is not evidence the event did not happen.
- A `missing` outcome with `not_parsed` or `not_retrieved` means it was
  processed and produced nothing, which is a **different** finding and worth
  reporting as such.

## Never turn an absence into a zero

`state` distinguishes cases the source distinguished:

| `state` | What the source did |
|---|---|
| `reported` | printed a value |
| `zero` | printed a zero — a real measurement |
| `blank` / `dash` | printed nothing, or a dash |
| `not_extracted` | we did not read that position |
| `absent` | stated the record, not this field |
| `gap` | no observation for the period, with a `reason` |
| `withheld` | gated by policy |

Only `reported`, `derived` and `zero` carry a number. A gap is not a zero and a
blank is not a zero. If you are asked for a total and one input is a gap, say
the total cannot be computed rather than treating the gap as nothing.

## Keep basis and status attached

A value travels with its period, unit, currency and basis. Two things the
preceding lab got wrong repeatedly:

- **A caveat belongs to its own figure.** A warning that preliminary actuals may
  be revised says nothing about next year's forecast. Do not carry it across.
- **Paired range endpoints are not a range of the ratio.** If revenue and EBITDA
  are each given as a range, the implied margin band is not the ratio of the
  endpoints unless the two ranges are known to move together, which they are
  not.

## When filings disagree, say so

`competing_observation_ids` means more than one filing reported the period and
the selection policy picked one. Report which was selected and that another
exists — do not silently present the chosen figure as the only one.

## When a call is refused

`outcome: "invalid"` means an argument is wrong, and `detail` says which. Fix the
argument; retrying the same call returns the same refusal, and the service is
not down. It charges nothing.

`outcome: "backend_error"` means the service failed on its side. Only
`retryable: true` is worth a retry; it does not mean the data does not exist.

## Cite what you actually read

Evidence carries an id, and where the release records it, an artifact and a
locator. `fjargreind_fetch` confirms an artifact exists and whether it is
retrievable; it never returns the bytes, so do not describe a document you have
only seen a snippet of. A resolvable citation proves the source exists — it
does not prove your claim about it.

## Two things worth saying out loud

- Responses carry `data_is_synthetic`. When it is true, nothing you report is a
  fact about a real company, and you should say so in the answer rather than
  the footnotes.
- Disclosure responses name the release they read. Two releases are not two
  versions of one report, and figures from different releases are not a time series.
- Market responses have `release: null` and `data_is_synthetic: false`. They read
  existing Millistream tables, independently of the synthetic disclosure fixture.
  Never combine a fixture's financial figures with real market prices.

## Read market data by instrument and source date

Discover `kind: "market_datasets"` and `kind: "market_instruments"`, then query
`dataset: "market_quotes"`, `dataset: "market_prices"` or
`dataset: "market_fundamentals"` with `insrefs`. Price queries require inclusive
`date_from` and `date_to`, spanning at most 366 days.

Instruments are the Icelandic market plus about 1,500 global benchmark listings
(`universe: "global"`, e.g. Marriott, Hilton, L'Oréal). Find one with `search`
(name, ticker or ISIN) rather than paging every instrument. A global listing has
daily prices and reported fundamentals (`market_fundamentals`, optional
`period_type` `annual`, `quarter`, `half` or `nine_months`; many European companies report half-years, not quarters, in the company's reporting currency), but no
latest quote: its newest daily close is the latest price. Fundamentals are
reported figures only, never forecasts; a period such as `2027-Q1` is a fiscal
period already reported.
Do not pass disclosure company ids, metrics or release ids to a market selection.
A missing or unverified company link does not invalidate an instrument row; do
not invent an issuer mapping.

Preserve decimal strings and currencies. Quote date/time use the returned source
timezone; capture time is not quote time. Historical prices carry their own
price dates. Stored quotes or prices can be stale, so do not describe them as
current without checking those dates. Native percent fields are already
percentages; do not multiply by 100. Raw OHLC and `adjusted_close` are different
series and must remain distinct.

Coverage gaps identify insrefs without returned records; they are not zeros.
Pagination does not establish market-wide completeness. Follow `next_cursor` as
the next `offset` using the same dataset, insrefs and dates. Source tables are
mutable: paginated reads are not a frozen disclosure release.


Describe missing rows only as missing from this read. Do not infer an ingestion
failure, why a row is absent, whether an exchange is open, or an issuer's domicile
from a quote timestamp or match status. Those explanations require separate
supporting data. A latest quote's last_price is not necessarily an official
closing price. Compare absolute dates; do not invent a trading calendar.
