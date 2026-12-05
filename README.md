# Multi-Manager-Fund-Finals

FINM 32800 (Portfolio and Risk Management) final project: **13.1 Multi-Manager Funds**.
Brief: <https://markhendricks.github.io/finm-portfolio/discussions/13.1.%20Multi-Manager%20Funds.html>

The project uses 153 published US long-short equity factors as stand-in pods. It tests three industry statements about multi-manager funds, prices own-P&L pay against netted pay, tests record-based pod removal, studies leverage, and decides on the offer.

## Files

| File | Contents |
|---|---|
| `Multi_Manager_Funds_Final_Project.ipynb` | Code, output and written answers, with sections matching the brief (1.1–6.6) |
| `data/project_multi_manager_20261122.xlsx` | Course data file. It is not in the repo; put it here before running the notebook |

The notebook looks for the data file in `data/`, `../Data/` and `../data/`, in that order.

## Running

```bash
pip install numpy pandas scipy matplotlib openpyxl jupyter
jupyter nbconvert --to notebook --execute --inplace Multi_Manager_Funds_Final_Project.ipynb
```

Section 4 runs 500 paired draws per window (seed 36700) and takes a few minutes.

## Data

Factor data: Jensen, Kelly and Pedersen, Global Factor Data ([jkpfactors.com](https://jkpfactors.com)), licensed [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/).
