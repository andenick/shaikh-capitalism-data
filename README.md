# RSCD — Replication of Shaikh (2016)

[![Replicator Check](https://github.com/andenick/shaikh-capitalism-data/actions/workflows/replicator_check.yml/badge.svg)](https://github.com/andenick/shaikh-capitalism-data/actions/workflows/replicator_check.yml)
[![License: MIT](https://img.shields.io/badge/Code-MIT-blue.svg)](LICENSE)
[![License: CC BY 4.0](https://img.shields.io/badge/Data-CC--BY--4.0-orange.svg)](LICENSE)
[![Version](https://img.shields.io/badge/Release-v1.6.1-green.svg)](https://github.com/andenick/shaikh-capitalism-data/releases/tag/v1.6.1)

Open replication and 1860–2025 extension of the empirical material in:

> Shaikh, Anwar (2016). *Capitalism: Competition, Conflict, Crises.* Oxford University Press.

The [series registry](series_registry.json) lists **118 series**. Of these,
110 come from 15 numbered chapters of the book. The other eight come from
four related studies, grouped under chapter 0 in the registry.

The [chopped directory](chopped/) contains 116 CSV files. The registry marks
S703 and S704 as unavailable.

## What's here

```
Publish/
├── README.md                  ← you are here
├── LICENSE                    ← MIT (code) + CC-BY-4.0 (data)
├── CITATION.cff               ← machine-readable citation
├── INSTALL.md                 ← environment setup
├── RELEASE_NOTES_v1.0.md      ← v1.0 changelog + roadmap
├── requirements.txt           ← Python deps
├── series_registry.json       ← canonical 118-series metadata
├── SUBSOURCE_METADATA.json    ← per-source provenance
├── SERIES_CORRESPONDENCE_MATRIX.json   ← Shaikh → modern source crosswalk
├── PIPELINE_STATE.json        ← stage progression (v1.0 = stage_8 complete)
├── ANU_LEDGER.json            ← series ledger (status, vintage, owner)
├── VALIDATION_REPORT.json     ← per-series V03 results (MAE, max_abs, n)
├── code/                      ← pipeline (S00, L01, P02, V03, M04, A05, O06)
│   ├── run.py                 ← orchestrator (--series / --health / --report)
│   ├── S00_setup/             ← config, cache, API clients
│   ├── L01_loaders/           ← 118 per-series loaders
│   ├── P02_processors/        ← 118 per-series constructors
│   ├── V03_validators/        ← 118 per-series validators
│   ├── O06_output/            ← generic chopped + extenbook writers
│   └── utils/paths.py         ← centralized path resolution
├── viz/                       ← Plotly Dash app
│   ├── app.py                 ← entrypoint
│   ├── data_loader.py
│   └── chart_builder.py
├── replicator/                ← self-contained reproduction package
│   ├── scripts/replicate.py   ← clean-venv end-to-end runner
│   ├── lib/                   ← bundled copy of code/
│   └── inputs_bundled/        ← SalvagedInputs + registries
├── anu/                       ← Anu replication-package layer (L##/P##/V##)
│   ├── series_registry.json   ← generated package registry (118 series)
│   ├── scripts/               ← per-source fetchers + construct + V01 gate
│   ├── dpr/                   ← per-source DPRs + series-family index
│   └── Makefile               ← make check (key-free) / make all
├── chopped/                   ← 116 chopped CSVs (the deliverable)
├── extenbooks/                ← 116 extension workbooks (XLSX)
├── research/                  ← 118 *_research.json dossiers (verbatim quotes)
├── docs/
│   ├── chapters/              ← per-chapter research summaries + adequacy reports
│   ├── series/                ← per-series DPRs + EPRs (236 docs)
│   ├── decisions/             ← 6 architectural decision records
│   └── methodology/           ← NIPA T7.11 FISIM remap + IFS line→SDMX remap
└── Build/
    ├── BUILD_NARRATIVE.md     ← stage-by-stage chronology
    ├── STEP_LOG.jsonl         ← 1,376 timestamped pipeline events
    ├── PHASE3_VALIDATION_REPORT.json
    ├── PHASE4_VALIDATION_REPORT.json
    └── VIZ_QUALITY_REPORT.json
```

## Setup

Everything below runs from `shaikh-capitalism-data`, the folder you cloned.

1. Install the dependencies: `pip install -r requirements.txt`
2. Create your settings file: copy `.env.example` to `.env` and set each variable. Every variable is
   optional for the key-free gate; `FRED_API_KEY` and `BEA_API_KEY` are needed for a live re-fetch.
3. Check the setup: `python scripts/check_setup.py` prints `OK` or `MISSING <name>: <how to fix>` for
   each item and exits 1 if a required one is missing.
4. First run: `python anu/scripts/V01_validate.py` (see Quickstart below).

Paths: root locations resolve in `paths.py` (command-line option, environment variable, `.env`,
`portable_paths.toml`, then a default inside the repository).

## Quickstart

```bash
git clone https://github.com/andenick/shaikh-capitalism-data.git
cd shaikh-capitalism-data
python -m venv .venv && .venv/Scripts/activate
pip install -r requirements.txt

# Key-free package gate (validates the shipped chopped/ against the registry)
python anu/scripts/V01_validate.py

# API keys
cp replicator/config/api_keys.env.example replicator/config/api_keys.env
# edit FRED_API_KEY (and optionally BEA_API_KEY)

# Smoke test (single series)
python replicator/scripts/replicate.py --series S201

# Full replication (~45 min)
python replicator/scripts/replicate.py --all

# Or through the anu package layer (per-source control + staged output)
python anu/scripts/P01_construct_series.py --all
python anu/scripts/P02_write_chopped.py
python anu/scripts/V01_validate.py --dir anu/data/final/chopped

# Browse interactively
python viz/app.py     # http://127.0.0.1:8050
```

See **[INSTALL.md](INSTALL.md)** for detailed environment setup,
**[replicator/README.md](replicator/README.md)** for clean-venv reproduction, and
**[anu/README.md](anu/README.md)** for the Anu replication-package layer.

## Headline results

| Metric | Value |
|--------|-------|
| Series authored | 118 |
| Series producing chopped output | 116 |
| Series data_unavailable | 2 (S703, S704) |
| Verbatim Shaikh quotes in research/ | 118/118 |
| Numbered chapters represented in the series registry | 15 |
| Mean validation MAE (face-value match) | < 1.5% |
| Visualization QA score | 11/11 PASS (+ 1 N/A) |

## Citation

The citation below refers to the [v1.6.1 release](https://github.com/andenick/shaikh-capitalism-data/releases/tag/v1.6.1). The counts above describe this checkout.

```bibtex
@misc{anderson2026rscd,
  author = {Anderson, Nicholas},
  title  = {RSCD: Replication and Extension of Shaikh (2016)
            ``Capitalism: Competition, Conflict, Crises''},
  year   = {2026},
  url    = {https://github.com/andenick/shaikh-capitalism-data},
  version = {1.6.1}
}

@book{shaikh2016capitalism,
  author    = {Shaikh, Anwar},
  title     = {Capitalism: Competition, Conflict, Crises},
  publisher = {Oxford University Press},
  year      = {2016}
}
```

## License

- Code: MIT
- Data: CC-BY-4.0 (require attribution to Shaikh + this repo)

See [LICENSE](LICENSE).

## Predecessor projects

Two earlier versions preceded this replication package.
- **Capitalism Data (CD)** — 105 series, Anu v4.x, frozen 2025
- **Capitalism Data v2 (CD2)** — 114 series, Anu v6.0, frozen 2026-04

Crosswalks: `MIGRATION/CD_to_RSCD_crosswalk.csv`, `MIGRATION/CD2_to_RSCD_crosswalk.csv`
