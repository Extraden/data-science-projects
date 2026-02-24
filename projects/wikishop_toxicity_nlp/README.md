# Toxic Comment Classification (WikiShop)

NLP project to classify toxic comments and optimize F1 score.

- **Type:** Text classification (NLP)
- **Main metric / outcome:** F1 ≈ 0.783

## Contents
- `notebook.ipynb` — the full analysis / modeling notebook
- `data/` — place datasets here (not included in the repository)

## Data
The original datasets from the course are **not included** in this repo (license/size).  
To run the notebook locally, put the required files into:

```
projects/wikishop_toxicity_nlp/data/
```

## How to run
From the repository root:
```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
jupyter lab
```

## Notes (portfolio version)
- Review / grading comments were removed.
- Dataset paths were normalized to `data/`.
- A reproducibility seed (`SEED = 42`) was added.

## Original course title (transliterated)
Proekt dlya "Vikishop"
