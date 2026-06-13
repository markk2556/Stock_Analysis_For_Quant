# AGENTS.md

## Cursor Cloud specific instructions

This repository ("Stock Analysis for Quants") is an educational collection of
quant-finance examples in five toolsets: `Python_Stock/` (Jupyter notebooks),
`R_Stock/` (R scripts), `Matlab_Stock/`, `Excel_Stock/`, and `PowerBI_Stock/`.
There is **no application server, database, API, build system, or
lint/test suite** — "running" the project means executing notebooks/scripts.

Only the **Python** notebooks are runnable headless on this Linux VM
(MATLAB, Excel, and Power BI are GUI desktop tools and cannot run here; R is
not installed by default). Treat the Python/Jupyter stack as the dev surface.

### Running the Python notebooks (the dev "application")
- Python deps are installed to `~/.local` (see `requirements.txt`). `~/.local/bin`
  is added to `PATH` via `~/.bashrc`, so `jupyter` is on `PATH` in new shells.
- Start JupyterLab (serves from the repo root):
  `jupyter lab --no-browser --ip=127.0.0.1 --port=8888 --ServerApp.token=devtoken`
  then open `http://127.0.0.1:8888/lab?token=devtoken`.
- Run a notebook headless: `jupyter nbconvert --to notebook --execute <file>.ipynb`.

### Non-obvious gotchas
- Many notebooks import the **deprecated** `fix_yahoo_finance` package and call
  `yf.pdr_override()`. That API no longer exists in the modern `yfinance`, so
  those exact cells will error. Use the modern `yfinance` API instead
  (`yfinance.download(ticker, start, end)`); the rest of each notebook
  (pandas/numpy/matplotlib analysis) works as written.
- Market data (`yfinance`, `pandas_datareader`) is fetched live from the
  internet. Yahoo Finance may intermittently rate-limit (HTTP 429); retry if a
  download fails. `PowerBI_Stock/^GSPC.csv` is bundled offline sample data.
- There is no lint/test/build pipeline; validation = executing a notebook and
  visually checking its outputs/plots.
