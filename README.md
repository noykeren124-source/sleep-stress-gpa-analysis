[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/noykeren124-source/sleep-stress-gpa-analysis/blob/main/notebooks/01_reproduce.ipynb)

# Sleep–Stress–GPA: Reproducible Analysis (User Dataset)

This repository reproduces **all** analyses from the student's report on sleep, stress, and academic performance using the provided dataset: `student_insomnia_numeric_shortnames.csv`.

**Included analyses (exactly as in the assignment requirements):**
- Normality (Shapiro–Wilk) + histograms
- Spearman correlation matrix
- Mann–Whitney U (by Gender; by Year groups)
- Fisher’s Z tests for comparing correlations between subgroups
- Multiple regression with interaction terms (Sleep×Stress, Sleep×Gender, Sleep×Year; and Stress×Sleep/Gender/Year)
- Bidirectional partial mediation (Sleep → Stress → GPA and Stress → Sleep → GPA)

All figures and tables are saved under `results/` and regenerate deterministically from the CSV.

---

## Quickstart

### Colab
```bash
!pip install -r requirements.txt
!python -m src.run_pipeline --config src/config.yaml --data data/raw/student_insomnia_numeric_shortnames.csv --out results
```

### Local (Python 3.10+)
```bash
python -m venv .venv && source .venv/bin/activate  # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python -m src.run_pipeline --config src/config.yaml --data data/raw/student_insomnia_numeric_shortnames.csv --out results
```

### Makefile one-liner
```bash
make all DATA=data/raw/student_insomnia_numeric_shortnames.csv OUT=results
```

---

## Config (`src/config.yaml`)
Matches detected columns in your CSV (edit if needed).

---

## Data
- The actual dataset is included under `data/raw/student_insomnia_numeric_shortnames.csv` for full reproducibility.
- If you must keep it private in the public repo, replace with an anonymized sample and update `data/README.md`.
