<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/MOHAMMED-GHANIM-SIDDIQUI/MOHAMMED-GHANIM-SIDDIQUI/main/assets/notebooks-dark.svg"><img src="https://raw.githubusercontent.com/MOHAMMED-GHANIM-SIDDIQUI/MOHAMMED-GHANIM-SIDDIQUI/main/assets/notebooks-light.svg" width="100%" alt="ML Notebooks. My early machine learning notebooks."></picture>

# Machine Learning Notebooks

A collection of notebooks from when I was learning machine learning. They cover regression, classification, NLP, computer vision and an early RAG experiment.

| Area | Notebooks |
| --- | --- |
| Regression | Gold price, house price, car price, housing |
| Classification | Diabetes, heart disease, loan status, wine quality, autism, rainfall, customer churn |
| NLP | Fake news, IMDB sentiment (LSTM) |
| Computer vision | Plant disease (CNN), face mask detection (CNN), OCR |
| RAG | Constitution of India |

All files are in the [`notebooks`](notebooks) folder, grouped by area.

## Setup

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install notebook pandas numpy scikit-learn matplotlib seaborn
```

Some notebooks also need TensorFlow or PyTorch, and some expect a dataset to be available locally.

## Note

These were written for practice and are kept as they were. They do not share a common structure, and the results have not been reviewed.
