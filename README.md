# Marketing Command Center

A single-page marketing dashboard driven by one JSON file. No build step, no dependencies, no dashboard subscription.

**[Live demo →](https://coteyanezg.github.io/marketing-command-center/)**

## Why

Most small teams do not need a BI tool. They need six numbers, the funnel, the channel table, and a short list of things that need a human, refreshed once a day, on a URL anyone can open.

The usual path to that is a paid dashboard product, three connectors, and a quarterly argument about whose definition of "qualified" is correct. This is the other path: your pipeline writes `data.json`, this page renders it, GitHub Pages serves it.

One HTML file. One JSON file. Roughly 300 lines of vanilla JS, including the charts.

## Use it

```bash
git clone https://github.com/coteyanezg/marketing-command-center.git
cd marketing-command-center/docs
python3 -m http.server 8000     # or any static server
```

Then point whatever produces your numbers (a cron job, an n8n workflow, a scheduled query) at `docs/data.json`, commit, and let Pages serve it.

## Data schema

```jsonc
{
  "generated_at": "2026-07-28T08:00:00Z",   // ISO 8601, rendered in the header
  "period": { "label": "21–27 Jul 2026", "days": 7 },

  "kpis": [{
    "label": "Signups",
    "value": 412,
    "previous": 447,            // same-length prior period, for the delta
    "format": "number",         // number | currency | percent
    "goal": 500,                // optional; drives the progress bar
    "direction": "up"           // which way is good. CAC is "down"
  }],

  "funnel":   [{ "stage": "Visitors", "count": 18420 }],
  "channels": [{ "name": "Organic", "sessions": 7310, "signups": 168, "cac": 0,
                 "trend": [92, 88, 101, 110, 115, 121, 128] }],
  "series":   { "labels": ["Mon"], "signups": [68], "activated": [24] },
  "alerts":   [{ "level": "warn", "text": "..." }]   // info | warn | error
}
```

Every field except `alerts` is required. Extra fields are ignored, so you can carry metadata for your own pipeline.

## Decisions worth stealing

**`direction` per KPI, not a global rule.** A CAC that falls is good; a signup count that falls is not. Dashboards that colour every decrease red train people to ignore the colour, which is worse than having no colour at all.

**Missing renders as `n/a`, never as `0`.** A zero is a claim that something happened zero times. `n/a` is the truth when the source did not answer. This is one of the most common ways a dashboard lies without anyone editing it.

**Goal progress instead of raw delta alone.** Week-over-week movement without a target is a number in search of a decision. Both are shown; the target is what makes the number actionable.

**An explicit "needs a human" section.** Anomaly text is written by whatever produces the JSON. It is the part people actually read, and giving it a home stops it from being buried under the charts.

**The fetch has a failure state.** If `data.json` cannot load, the page says so. It does not render an empty dashboard that reads as "a quiet week", which is the single most dangerous failure mode a dashboard has.

**Charts are hand-rolled SVG.** About 40 lines for the line chart and 10 for the sparklines. A charting library would be 200 KB to draw five polylines, and would make the page depend on a CDN that a strict environment will block.

## Feeding it

Whatever writes the JSON is your business. The shape that works:

```
scheduled job (cron / n8n / Actions)
  → query CRM + analytics for this period and the prior one
  → detect anomalies, write the alert strings
  → write docs/data.json
  → commit and push
```

A GitHub Actions workflow on a schedule can do all of it and needs no server. Two rules for the writer, both learned the hard way:

- **Compare same-weekday periods.** "Last 7 days vs the 7 before" silently breaks the first time a job runs late.
- **Omit a field rather than writing a placeholder zero.** The page is built to handle absence; it cannot detect a fake number.

## Customizing

Colors are CSS custom properties at the top of `index.html`. It follows the system light/dark preference and honours a `data-theme` attribute on `<html>` if you want a manual toggle.

To add a section, add an array to the JSON and a render function. Every existing section is under 25 lines, and none of them know about each other.

## License

MIT. See [LICENSE](LICENSE).
