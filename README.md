# Geography + AI: Teaching Notebooks

[![notebooks](https://github.com/junyilee7/geography-ai-teaching/actions/workflows/notebooks.yml/badge.svg)](https://github.com/junyilee7/geography-ai-teaching/actions/workflows/notebooks.yml)

![overview](assets/overview.png)

A growing, open collection of reproducible Jupyter notebooks for **bringing AI and computational methods into geography and hydrology teaching**. Each notebook is a self-contained module: it pairs a clear narrative with runnable code, so that students — and other instructors — can learn by executing every cell.

Maintained by **Jun-Yi Lee (李俊逸), Ph.D.**, a hydrologist and geographer. The collection is updated over time as new datasets, methods, and classroom-tested patterns are added.

## Featured: rainfall prediction with explainable ML

Notebook 1 builds an honest, end-to-end machine-learning workflow on **real daily climate
observations** (NOAA GHCN, 2012–2015), with a temporally honest train/test split and the skill
scores hydrologists actually use. Headline results on the held-out test period:

| Task | Metric | Result | No-skill AP reference |
|---|---|---|---|
| Wet-day occurrence | ROC AUC | **0.80** | — |
| Heavy-rain event (>10 mm) detection | PR AUC | **0.33** | 0.09 (**3.5× lift**) |
| Exact daily-total regression | NSE | **0.08** | *(honest counterpoint — see below)* |

![Heavy-rain detection](assets/fig3_heavy_rain.png)

The scientific message is the *asymmetry*: rainfall **occurrence and exceedance** carry a learnable
signal from antecedent wetness and seasonality in this Seattle dataset, while the **exact daily total**
has low skill with this model and these day-before drivers (NSE ≈ 0.08). This is a reason to test
threshold-driven sampling in catchment hydrology, not a limit on rainfall predictability in general.
The pipeline includes a loader template for **Taiwan Central Weather Administration (CWA) /
Water Resources Agency** data; no Taiwan station has been validated in the notebook yet.

## December 2026 update: verify the GIS algorithms

Notebook 2 now computes D8 flow direction without wrap-around at the DEM boundary and uses
an elevation-ordered accumulation, not a fixed number of iterations. Four checks in the notebook
verify that a 3 × 3 slope accumulates nine cells, an 80-cell slope accumulates all 80, a left-edge
plateau does not drain across the opposite edge, and terminal accumulations on the synthetic DEM
sum to the number of cells. These are checks against known digital inputs, not field validation.
The wetness index uses an illustrative 30 m grid and leaves zero-slope cells undefined.

The published rainfall metrics above were also reproduced (after rounding) from the committed
Seattle CSV in a numerical check with Python 3.12.16 and scikit-learn 1.8.0. Plots and notebook
rendering were not rerun in that check; the full notebook execution workflow remains to be run.

## Why this repository exists

Geography students increasingly need to read data, write a little code, and use AI tools critically. These notebooks are designed around three principles:

1. **Runnable examples without licensed software** — the rainfall module uses committed, citable observations; the DEM module uses a synthetic grid; the generative-AI module uses illustrative stub responses. The default examples require no API keys.
2. **Narrative first** — the markdown cells explain *why*, not just *how*, so a notebook can be read like a short chapter.
3. **AI as a thinking tool, not an oracle** — where AI is used, students are asked to evaluate and critique its output, never to accept it blindly.

## Notebooks

| # | Notebook | Topic |
|---|---|---|
| 1 | `notebooks/01_rainfall_pattern_ml.ipynb` | Predicting rainfall occurrence & heavy-rain events with explainable ML, on real NOAA observations |
| 2 | `notebooks/02_watershed_gis_python.ipynb` | Watershed analysis from a synthetic DEM with pure Python and hand-checkable D8 tests |
| 3 | `notebooks/03_ai_in_geography_teaching.ipynb` | Generative AI as a geography-teaching companion |

Each notebook works on its own; there is no required order.

## Running the notebooks

```bash
git clone https://github.com/junyilee7/geography-ai-teaching.git
cd geography-ai-teaching
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
jupyter lab
```

GitHub also renders `.ipynb` files in the browser, so the notebooks can be read without running anything.

To regenerate the teaching templates, run `python _build_notebooks.py` from the repository root.
It rewrites modules 02 and 03 only. Module 01 is the newer published real-data workflow and
must not be replaced by the older synthetic experiment retained in the generator.

## Topics covered

- Supervised ML on real hydrometeorological time series: feature engineering (seasonality encoding, antecedent precipitation index), temporally honest validation, NSE and classification skill scores, and explainability (permutation importance, partial dependence)
- Digital elevation model analysis: flow direction, flow accumulation, stream networks, hypsometry, wetness index
- Practical patterns for using large language models and vision models in the classroom
- Critical evaluation of AI output as a learning objective

## Roadmap

This repository is a living resource, updated on a [monthly rhythm](UPDATE_CHECKLIST.md). Planned additions include sequence models (LSTM/Transformer) for streamflow, remote-sensing image classification, and a Taiwan open-data (CWB/WRA) workflow building on the loader stub in notebook 1. Suggestions are welcome via Issues.

## Citation

> Lee, J.-Y. (2026). *Geography + AI: Teaching Notebooks*. GitHub. https://github.com/junyilee7/geography-ai-teaching

## License

Released under the [MIT License](LICENSE). The educational narratives in the markdown cells may be reused in teaching with attribution.
