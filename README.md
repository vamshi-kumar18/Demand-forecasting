# Retail demand forecast

Plan stock for January 2018 using 30 days of synthetic forecasts for three stores and five products.

![Interactive dashboard](preview.png)

## What the results show

Across 15 series, final 90-day MAPE was 9.22% for LightGBM and 18.81% for a weekly baseline. Average LightGBM MAPE over three folds was 11.21%. These results describe synthetic sales only.

## Publish on GitHub Pages

Upload the contents of this folder to a dedicated repository. Keep docs/index.html directly under docs. Under Settings → Pages choose Deploy from a branch, main and /docs, then save. Use the URL GitHub provides after deployment.

Preview the site with `python3 -m http.server 8080 --directory docs` and open http://localhost:8080/. The site uses fixed synthetic results. Retraining the Python model does not change the public sample.

## Run locally

Start in the repository root. Use Python 3.11. On Windows use py -3.11 and activate with .venv\Scripts\Activate.ps1 in PowerShell.

```bash
python3.11 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m src.train
python -m src.backtest
python -m streamlit run app/streamlit_app.py
```

Open http://127.0.0.1:8501/. Training writes forecasts and backtesting writes the dashboard comparison files. Regenerate both after changing the input. Prefect is optional.

## Verify and explore

Run `python -m pytest -q` from the repository root. See [technical notes](REFERENCE.md) for the data and approach.

- **docs/** contains the published site. Keep private data, credentials and model files out of this directory.
- **src/** contains the analysis and data preparation code.
- **tests/** contains automated checks.
- **app/** contains the dashboard source.

Review data and third-party licensing before redistribution. Only publish material you are authorized to share.
