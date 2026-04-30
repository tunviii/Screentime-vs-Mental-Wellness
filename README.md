# Screentime vs Mental Wellness

![Status](https://img.shields.io/badge/status-Research%20Ready-brightgreen)
![Python](https://img.shields.io/badge/Python-3.11-blue)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange?logo=jupyter)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-blue?logo=pandas)
![Rows](https://img.shields.io/badge/Rows-400-brightgreen)

## Overview

This project explores how screen usage relates to mental wellness using a real-world dataset. It combines data cleaning, exploratory data analysis, statistical modeling, and visual storytelling in a Jupyter notebook.

Key goals:

- Evaluate correlations between screen time and mental wellness
- Compare leisure screen time against work screen time
- Analyze how stress, sleep, exercise, and work mode affect wellness
- Generate visual insights with polished charts and summary statistics

## Project Files

- `Screentime_vs_Mental_Wellness.ipynb` — interactive notebook with code, analysis, and visualizations
- `ScreenTime vs MentalWellness.csv` — raw dataset used for the study

## Dataset Summary

- Samples: 400 rows
- Columns: 16 fields
- Main features:
  - `screen_time_hours`
  - `leisure_screen_hours`
  - `work_screen_hours`
  - `sleep_hours`
  - `sleep_quality_1_5`
  - `stress_level_0_10`
  - `productivity_0_100`
  - `exercise_minutes_per_week`
  - `social_hours_per_week`
  - `mental_wellness_index_0_100`

> Note: The notebook drops the extra unnamed column and removes duplicates as part of cleaning.

## Visualizations

The notebook creates multiple visual outputs to illuminate trends and relationships:

- Correlation heatmap for wellness-related variables
- Scatterplots of screen time versus mental wellness with regression lines
- Stress and sleep quality distributions by wellness tier
- Wellness by work mode and occupation
- Bubble chart showing exercise, social activity, and screen time effects
- Pairplot of key wellness drivers by tier

## Key Findings

- **Screen time has a moderate negative correlation** with mental wellness, especially leisure screen time.
- **Stress is the strongest negative predictor** of wellness in this dataset.
- **Better sleep quality and sufficient sleep** are strongly linked to higher wellness scores.
- **Exercise correlates positively** with better mental wellness.
- **In-person workers tend to show higher wellness** than remote workers in this sample.
- **Leisure screen time appears more harmful** to wellness than work screen time.

## How to Run

### Run in Google Colab

1. Open Google Colab: https://colab.research.google.com/
2. Upload `Screentime_vs_Mental_Wellness.ipynb`.
3. Upload or mount the dataset file `ScreenTime vs MentalWellness.csv`.
4. Run the notebook cells sequentially.

> Tip: Use `files.upload()` in Colab or connect Google Drive if you want to persist the dataset between sessions.

## Recommended Next Steps

- Add a classification model to predict wellness tier
- Test whether screen time effects differ by age or gender
- Compare remote and in-person workers with multivariate regression
- Build an interactive dashboard for live exploration

## Notes

- The dataset uses a 0–100 mental wellness index.
- Derived features include `leisure_ratio`, `wellness_tier`, and `sleep_adequate`.
- Visualizations are saved as PNG files in the notebook when executed.

---

## Contact

If you want to extend this analysis, feel free to explore the notebook and customize the visualizations.
