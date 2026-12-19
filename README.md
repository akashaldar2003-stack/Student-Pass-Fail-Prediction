# Student-Pass-Fail-Prediction
An exploratory data analysis (EDA) Jupyter / Google Colab notebook (`Student_Pass_Fail_Prediction.ipynb`) focused on loading, inspecting, and initially visualizing student academic records as preparation for pass/fail classification (logistic regression)[cite: 1].

## Overview

The notebook sets up standard Python data science libraries, reads an Excel dataset from Google Colab storage, reviews sample rows and DataFrame metadata, and generates a line plot comparing attendance percentage against pass/fail outcomes[cite: 1].

## Notebook Workflow

- **Imports:** Loads `pandas`, `numpy`, `matplotlib.pyplot`, and `seaborn`[cite: 1].
- **Data Loading:** Reads `/content/aakash_logistic_regression.xlsx` (2,000 rows × 7 columns in the raw load output)[cite: 1].
- **Data Preview & Info:** Displays `df.head()` and `df.info()` (reflecting 1,958 non-null entries across 6 columns in the inspected `df` state, using ~107.1 KB of memory)[cite: 1].
- **Visualization:** Plots `attendance_pct` versus `result` using a red dashed `matplotlib` line chart with gridlines[cite: 1].

## Dataset Schema (Observed in Notebook)

- `student_id` — Student identifier (present in raw Excel preview; not shown in the 6-column `df` summary)[cite: 1]
- `gender` — Categorical / object gender labels[cite: 1]
- `attendance_pct` — Attendance percentage (`float64`; raw summary notes out-of-range values from `-100.0` to `976.8`)[cite: 1]
- `study_hours_per_day` — Daily study hours (`float64`; raw summary notes values from `-6.6` to `64.0`)[cite: 1]
- `previous_score` — Prior score (`int64`, `30`–`95` in raw summary)[cite: 1]
- `assignments_submitted` — Count of submitted assignments (`float64`, `0.0`–`10.0`, with missing `NaN` values in raw rows)[cite: 1]
- `result` — Target outcome (`Pass` / `Fail`)[cite: 1]

## Tech Stack & Environment

- **Runtime:** Python 3 (Google Colab metadata)[cite: 1]
- **Libraries:** `pandas`, `numpy`, `matplotlib`, `seaborn` (plus Excel reading support via `pandas.read_excel`)[cite: 1]

## Notes & Current Limitations

- The attached notebook only contains the initial EDA and plotting steps; data cleaning (handling `NaN`s, whitespace/category inconsistencies, and extreme outliers in `attendance_pct` and `study_hours_per_day`), train/test splitting, logistic regression training, and evaluation metrics are not yet included[cite: 1].
- `df` is referenced in `df.head()` and `df.info()` without an assignment cell shown in the notebook snapshot, and the file path (`/content/aakash_logistic_regression.xlsx`) is tied to a Colab environment[cite: 1].
