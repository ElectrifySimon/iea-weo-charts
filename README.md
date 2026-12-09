<p align="center">
  <img src="assets/logo.png" alt="" width="56" height="56">
</p>

<h3 align="center">IEA WEO 2026 charts</h3>

<p align="center">Every chart figure from the World Energy Outlook 2026, redrawn for a screen.</p>

<p align="center">
  <a href="https://electrifysimon.github.io/iea-weo-charts/"><img alt="live" src="https://img.shields.io/badge/live-open-FFB020?style=flat-square&labelColor=3A434E"></a>
  <img alt="licence" src="https://img.shields.io/badge/licence-MIT-2A323C?style=flat-square&labelColor=3A434E">
</p>

<p align="center">
  <img src="assets/screenshot.png" alt="IEA WEO 2026 charts" width="900">
</p>

Chart figures of the IEA World Energy Outlook 2026, lifted out of the report and rebuilt in ECharts so a figure can be read at screen size. Digitised series sit in `charts.json` and are drawn from `data.js`, while the original plates stay in `figs/` beside the data, so any redrawn point can be checked against the page it came from.

| Field | Value |
|---|---|
| What it is | Chart gallery rebuilding the figures of the World Energy Outlook 2026 |
| Source | IEA World Energy Outlook 2026, chart figures |
| Contents | `charts.json`, `data.js`, original plates in `figs/` |
| Live page | https://electrifysimon.github.io/iea-weo-charts/ |
| Build | None; open `index.html` |
| Status | Experiment, no support and no roadmap |

```bash
open index.html
```

## Constraints

Figures belong to the edition they came from and are not updated when the report revises a series. Digitised values carry the reading error of the digitisation, the plates in `figs/` are the record of what was read, and the page is an experiment with no support commitment.

## Licence

The code in this repository is MIT licensed; see LICENSE. Third-party data republished here remains subject to the terms of its original publisher, and those terms, not the MIT licence, govern its reuse.
