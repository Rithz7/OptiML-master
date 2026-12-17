# OptiML Suite

**A no-code AutoML web app: upload a CSV, then clean, profile, explore and train models on it, and download the best model.**

Published as *"OptiML Suite: Streamlined Solutions for Data-Driven Model Development,"* Proc. ICRDCT 2025, SciTePress. Built as a team project.

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?logo=streamlit&logoColor=white) ![PyCaret](https://img.shields.io/badge/PyCaret-AutoML-00A6D6) ![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white)

## Results

In the paper, OptiML's best models beat Google AutoML and H2O.ai on three benchmark datasets:

| Dataset | OptiML accuracy |
|---|---|
| Titanic | 80.1% |
| Diabetes | 89.3% |
| Loan Default | 92.1% |

## How it works

The app has four steps, one per page in the sidebar:

1. **Upload File:** load any CSV.
2. **Data Profiling and Cleaning:** one click removes duplicates, imputes missing values, and parses money, date, time and text columns (`autocleandata.py`). A profile report shows an overview, per-column statistics and correlations (`profilingdata.py`). You can download the cleaned CSV.
3. **Data Analysis:** pick X and Y columns, and the app suggests chart types that fit their data types (`data_ana.py`).
4. **Model Generation:** pick a target column. The app detects whether it's numeric (regression) or categorical (classification), removes outliers, encodes and scales features (`preprocessingdata.py`), and uses PyCaret to train and compare its full model library (`mlmodels.py`). It then shows a leaderboard and the best model.

The best model downloads as `model_package.zip`, which contains the pickled model, its label encoders and a JSON schema of its inputs. You can upload the package to the companion [prediction app](https://optimlsuite-app.streamlit.app/) to make predictions from a form.

## Run it locally

PyCaret 3 needs Python 3.9–3.11.

```bash
python -m venv .venv
source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install -r requirements.txt
streamlit run app.py
```

Then open http://localhost:8501.

## Project structure

| File | Purpose |
|---|---|
| `app.py` | Streamlit app and page navigation |
| `autocleandata.py` | Automatic data cleaning |
| `profilingdata.py` | Profile report: overview, variables, correlations |
| `data_ana.py` | Interactive charts |
| `col_datatype.py` | Detects each column's variable type |
| `preprocessingdata.py` | Outlier removal, encoding, scaling |
| `mlmodels.py` | PyCaret training, leaderboard, model package export |
