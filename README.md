# HDB Resale Prices

Analysis of HDB resale flat prices in Singapore. "Residential property" means HDB resale flats only; the data has no private property.

## Contents

| File | Description |
|---|---|
| `01_model_prediction.ipynb` | **Model Prediction Task I and II.** Data preparation, exploratory analysis, linear regression, random forest and XGBoost, factor analysis (SHAP and what-if tests), recommendations and limitations, and building a model in-house |
| `02_link_analysis.ipynb` | **Link Analysis Task I, II and III.** Graph construction and components, graph algorithms (degree centrality, PageRank, Louvain), and price prediction with graph neural networks (GraphSAGE and R-GCN) |
| `requirements.txt` | Pinned Python packages |

## Setup

Tested with Python 3.12 on Windows. No GPU is needed: every model runs on CPU.

**Windows**
```
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
```

or with uv:
```
uv venv --python 3.12
.venv\Scripts\activate
uv pip install -r requirements.txt
```

**Linux / macOS**
```
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt --extra-index-url https://download.pytorch.org/whl/cpu
```
On Linux, the extra index makes `pip` install the smaller CPU-only build of PyTorch. On Windows, the default build is already CPU-only.

## Data

Place the five CSV files in a folder named `HDB` next to the notebooks. `01_model_prediction.ipynb` uses all five files. `02_link_analysis.ipynb` uses only `resale-flat-prices-based-on-registration-date-from-jan-2017-onwards.csv`.

The notebooks read the data with relative paths, so run them from this folder. Keep the original file names from HDB_Prices.zip

## Running the notebooks

1. Open the folder in VS Code (or JupyterLab) and select the `.venv` interpreter as the notebook kernel.
2. Choose **Restart & Run All**. Run time depends on the CPU: roughly 1 to 4 minutes for `01_model_prediction.ipynb` and 7 to 17 minutes for `02_link_analysis.ipynb` (most of it is training the GNNs).
3. Random seeds are fixed (42), so results should reproduce closely. Small differences are possible across library versions or CPUs.

## Summary of results

**Model Prediction** (826,581 sales, Jan 1990 to Sep 2020)
- Models are trained on 1990 to 2018 sales and tested on 2019 to Sep 2020 sales (a time-based split). The model is chosen on 2018 data, before the test set is used.
- XGBoost is the best model: about **6.8%** average error on the test period, against 7.5% for random forest and 12.2% for linear regression.
- The market trend over time is the biggest factor, about 2.5 times more important than any single flat feature. Among flat features: floor area, town, flat type, remaining lease, storey. Town alone moves the price from about -16% (Woodlands) to +33% (Marine Parade).
- Adding street name cuts the error to 5.9%. The town-only model is kept for explaining factors.
- The main recommendation is to track a like-for-like price index, then study policy timing before choosing measures.
- The findings are associations, not causal effects. Section 5 of the notebook has the recommendations and limitations.

**Link Analysis** (80,374 sales, Jan 2017 to Sep 2020)
- The graph has 89,834 nodes and 250,529 edges. Each listing links to its building, flat type and flat model, buildings link to streets, and streets link to towns.
- The graph is one connected piece, held together by the flat type and flat model nodes. Without them, it splits into 26 town components.
- Degree centrality and PageRank rank the same nodes first and agree almost exactly. Louvain finds 35 communities (modularity 0.58) that group similar flats across towns.
- R-GCN predicts price to within about **6.8%** on average on the 2020 test period, matching XGBoost (7.1%) and beating GraphSAGE (8.1%) and linear regression (8.7%). The graph adds no accuracy over XGBoost.
