# Student Performance Analysis (EDA)

Exploratory Data Analysis on the UCI Student Performance dataset (`student-por.csv`, 649 records and 33 attributes) to examine how study time, past failures, absences, and earlier grades (`G1`, `G2`) relate to final academic performance (`G3` and `avg_grade`).

## Tools & Environment
- Python, Pandas, Matplotlib, Seaborn
- Jupyter Notebook in VS Code (`.venv`)

## Project Structure
- `data/student-por.csv` — Dataset
- `notebooks/analysis.ipynb` — Exploratory analysis and visualisations
- `README.md` — Project overview and key findings

## Key Insights
- **Grade progression (`G1`, `G2`, `G3`):** Earlier grades strongly correlate with `avg_grade` (`G2` ~ `0.97`, `G1` ~ `0.93`).
- **Study time:** Higher `studytime` (`3` and `4`) aligns with higher mean `avg_grade` (`~12.81`–`12.82`) compared to `studytime = 1` (`~10.68`).
- **Past failures:** `failures` shows a moderate negative correlation (`-0.41`) with `avg_grade`.
- **Absences:** Overall correlation between `absences` and `avg_grade` is weak negative (`~-0.13`), with a few high-absence outliers.