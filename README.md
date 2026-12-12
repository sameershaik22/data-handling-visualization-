# Data Handling and Visualization

A collection of Jupyter notebooks covering introductory data preparation, data cleaning, and visualization exercises in Python.

## Notebooks

| Notebook | Focus |
|---|---|
| `DHV-PR3-A.ipynb` | Data wrangling, missing-value inspection, and cleaning operations with pandas |
| `DHVP3.ipynb` | Practical data-handling and visualization exercises |
| `Matplotlib-PracticeLab.ipynb` | Matplotlib practice and plotting exercises |

The repository also includes a small CSV dataset used by the exercises.

## Topics covered

- Loading tabular data into pandas DataFrames
- Inspecting data types, dimensions, and summary information
- Detecting missing values and duplicate records
- Cleaning and transforming columns
- Exploring data with plots and visual summaries

## Getting started

Use Python 3 and Jupyter Notebook or JupyterLab.

```bash
python -m venv .venv
# Windows
.venv\\Scripts\\activate
# macOS / Linux
source .venv/bin/activate

pip install pandas numpy matplotlib seaborn jupyter
jupyter notebook
```

Open a notebook and run its cells in order. Some notebooks may use local file paths; update those paths to match your environment.

## Purpose

These notebooks are learning and practice materials. Results depend on the sample data and execution environment and should not be treated as production data pipelines.
