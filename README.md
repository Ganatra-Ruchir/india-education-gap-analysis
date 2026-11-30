# India Education Atlas

[Open the dashboard](https://india-education-gap-analysis.vercel.app/) · [Research transparency](legal.html) · [Historical methodology](docs/METHODOLOGY.md)

Independent education research and interactive comparisons, framed around UN Sustainable Development Goal 4. The current web interface and the original Python analysis have different data vintages; do not combine their values as a continuous trend.

## Current web dashboard

Open `index.html` through a local static server:

```sh
python -m http.server 8000
```

Visit http://localhost:8000/. The interactive Plotly charts load a third-party script; internet access is needed for that dependency.

| Dataset shown in the current interface | Coverage / interpretation |
|---|---|
| PLFS 2025, Table 7 | Literacy, age 7+, male/female estimates; gender gap calculated from published rounded figures |
| UDISE+ 2025–26, Tables 4.12 and 6.13 | Secondary-school pupil–teacher ratio and dropout; classes 9–10 |
| Census 2011 / UDISE 2015–16 | Historical archive and reproducible Python analysis described below |

The latest interface includes a 36-jurisdiction comparison, ranked indicators, benchmark screening and CSV exports. National benchmark values are published national figures, not official policy targets or unweighted state averages. The state matrix is non-geographic; the political map remains suspended until suitable verified boundaries are available.

**Verification status:** The dashboard cites MoSPI and the Ministry of Education. Some school indicators were transcribed through India by Numbers; full independent original-table reconciliation and source-specific reuse checks remain outstanding. This documentation describes the current checked-in interface, not an independent validation of all its figures. See [legal and research transparency](legal.html#sources) for the source register and limitations.

Different survey populations, reference periods, definitions and school-level denominators mean these releases are not a harmonised time series. This is descriptive research, not a government ranking, funding recommendation or certified official publication.

## Historical research archive

![Higher-literacy states tend to have smaller gender gaps](outputs/03_literacy_vs_gender_gap.png)

The original Python project uses a cached 2015–16 UDISE state-level file, accessed via a Kaggle mirror. Its literacy figures are from the 2011 Census, not literacy measured in 2015–16. [Historical source definitions and formulas](docs/DATA_SOURCES.md).

## What this project shows

- **Data cleaning & validation** — parsing a 630-column raw administrative file down to a clean state-level table, fixing inconsistent state-name formatting
- **Ranking & comparison** — literacy across 35 states/UTs
- **Segmentation** — male vs. female literacy, and the gap between them
- **Correlation analysis, reported honestly** — including a null result (see below)
- **Communication** — a clean findings summary and four publication-ready charts

---

## Historical key findings

*(2015-16 UDISE state-level data — a single-year snapshot, not a trend; see [`docs/METHODOLOGY.md`](docs/METHODOLOGY.md))*

- Literacy ranges from **63.8% (Bihar) to 93.9% (Kerala)** — a ~30-point spread.
- The **gender gap is widest in Rajasthan (27.9 points)**, followed by Jharkhand and Chhattisgarh.
- **Higher-literacy states have meaningfully smaller gender gaps** (r ≈ -0.74) — literacy gains and gender parity move together in this data.
- **Classroom crowding does *not* clearly track exam outcomes** — pupil-teacher ratio vs. Class 10 pass rate shows only a weak correlation (r ≈ -0.13). Reported as a genuine null result, not dropped or reframed to manufacture a stronger story.

![Gender gap by state](outputs/02_gender_gap.png)
![Classroom crowding vs pass rate](outputs/04_ptr_vs_pass_rate.png)

---

## Reproduce the historical analysis

```bash
# 1. install dependencies
pip install -r requirements.txt

# 2. run the analysis (writes charts + findings to outputs/)
python src/analysis.py

# 3. run the tests
pytest -q
```

Or open `notebooks/exploration.ipynb` to step through it interactively.

---

## Project structure

```
india-education-analysis/
├── data/        # cached real UDISE CSV (see docs/DATA_SOURCES.md)
├── src/
│   ├── data.py       # load + clean the raw UDISE file, derive metrics
│   └── analysis.py   # findings + charts
├── tests/       # pytest suite
├── notebooks/   # interactive exploration
├── outputs/     # generated charts + findings.md
├── docs/
│   ├── DATA_SOURCES.md  # source, license, derived-column formulas
│   └── METHODOLOGY.md   # what this cross-section can and cannot claim
├── requirements.txt
└── README.md
```

---

## Historical dataset limitations

- **Single-year cross-section (2015-16)** — no trend analysis. An earlier version of this project simulated a multi-year trend from synthetic data; this rebuild deliberately does not repeat that.
- **Telangana is excluded** — its literacy figures are missing in this release (it split from Andhra Pradesh in 2014). Documented, not zero-filled.
- **Delhi's Class 10 pass rate is missing**, not 0% — the source data shows zero students appeared that cycle.
- Full details in [`docs/METHODOLOGY.md`](docs/METHODOLOGY.md).

---

## Historical research roadmap

- [ ] Independently reconcile newer dashboard values against original publisher tables.
- [ ] Build a comparable time series only after harmonising definitions, geography and denominators.
- [ ] Add district-level drilldown when verified source data and permitted geographic boundaries are available.

---

## License

The project's code is MIT-licensed. Underlying data, maps, publications and third-party software remain subject to their own terms; see the [source register](legal.html#sources) and [historical data documentation](docs/DATA_SOURCES.md).

## Author

Ruchir Ganatra — [portfolio](https://ruchirganatra-github-io.vercel.app) · aspiring data analyst focused on education and social-impact data.

*The historical UDISE data was accessed via a Kaggle mirror. All releases are independent research, not commissioned, affiliated with, or endorsed by source agencies.*
