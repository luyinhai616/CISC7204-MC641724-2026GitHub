# CISC7204 Class B Team 05 | Final Project Archive

## Project

First-order delivery experience and 180-day repeat purchasing. Olist is the main prediction dataset. The separate UCI Online Retail II section describes retail customer segments.

**Companion GitHub repository**  
https://github.com/luyinhai616/CISC7204-MC641724-2026GitHub/tree/main/cisc7204-Class_B-Team_05-FinalProject
The project data archive is available in GitHub Releases due to GitHub's file size limit.

[Download Project.Data.zip (112 MB)](https://github.com/luyinhai616/CISC7204-MC641724-2026GitHub/releases/download/v1.0/Project.Data.zip)

## Archive contents

- `Team05_Analysis.ipynb` contains the executed analysis, saved output and visual storytelling review.
- `Team05_Analysis.py` contains the original analysis script. `run_notebook.py` is the reproduction entry point.
- `raw data/` contains original Olist tables, UCI workbook.
- `data cleaning/` contains two cleaned inputs, the cleaning notebook and script, and the data dictionary.
- `data analysis/` contains seven figures, 23 CSV tables, a run summary and an audit log.

The Olist input tables and UCI workbook match the SHA-256 values in the saved run summary.

## Reproduction

Extract the ZIP and change into the top-level folder. Use Python 3.12 and install the recorded dependencies in a fresh environment.

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```
The program generates data analysis results upon execution, including seven figures, 23 CSV tables

## Order definition and version

The copied Notebook and results use the delivered-order rule. The saved run has 48,642 eligible customers, 766 repeat purchasers and a test set of 9,729. The submitted report records 48,594 eligible customers, 769 repeat purchasers and a test set of 9,718. The Notebook's `placed` sensitivity case reproduces the report's cohort counts. The report's version also uses a different model split. The provided archive records the executed outputs above.

## Data sources

- [Olist Brazilian E-Commerce Public Dataset](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)
- [UCI Online Retail II](https://archive.ics.uci.edu/dataset/502/online+retail+ii)
