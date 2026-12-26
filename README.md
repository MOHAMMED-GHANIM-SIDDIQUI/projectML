<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/MOHAMMED-GHANIM-SIDDIQUI/MOHAMMED-GHANIM-SIDDIQUI/main/assets/notebooks-dark.svg"><img src="https://raw.githubusercontent.com/MOHAMMED-GHANIM-SIDDIQUI/MOHAMMED-GHANIM-SIDDIQUI/main/assets/notebooks-light.svg" width="100%" alt="ML notebooks"></picture>

# ProjectML Notebook Portfolio

![Python](https://img.shields.io/badge/Python-Notebook%20Portfolio-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Machine Learning](https://img.shields.io/badge/Machine%20Learning-Classification%20%7C%20Regression%20%7C%20NLP-F7931E?style=for-the-badge)
![Deep Learning](https://img.shields.io/badge/Deep%20Learning-CNN%20%7C%20LSTM-203a43?style=for-the-badge)

This repository is a legacy notebook collection from my early machine-learning learning path. It contains multiple supervised learning, NLP, deep learning, and RAG experiments.

## Repository Purpose

This repo is best understood as a learning archive and breadth signal. The notebooks show practice across common ML problem types, but they are not yet organized as production applications.

## Notebook Index

| Area | Notebook |
|---|---|
| Regression | `notebooks/regression/gold_price_prediction.ipynb`, `notebooks/regression/house_price_prediction.ipynb`, `notebooks/regression/car_price_prediction.ipynb`, `notebooks/regression/housing_task.ipynb` |
| Classification | `notebooks/classification/diabetes_prediction.ipynb`, `notebooks/classification/heart_disease_prediction.ipynb`, `notebooks/classification/loan_status_prediction.ipynb`, `notebooks/classification/wine_quality_prediction.ipynb`, `notebooks/classification/autism_prediction.ipynb`, `notebooks/classification/rainfall_prediction.ipynb`, `notebooks/classification/customer_churn_prediction.ipynb` |
| NLP | `notebooks/nlp/fake_news_prediction.ipynb`, `notebooks/nlp/imdb_sentiment_lstm.ipynb` |
| Computer Vision | `notebooks/computer_vision/plant_disease_cnn.ipynb`, `notebooks/computer_vision/face_mask_detection_cnn.ipynb`, `notebooks/computer_vision/ocr.ipynb` |
| RAG | `notebooks/rag/constitution_rag.ipynb` |

## Project Structure

```text
projectML/
|-- README.md
`-- notebooks/
    |-- classification/
    |-- computer_vision/
    |-- nlp/
    |-- rag/
    `-- regression/
```

## Architecture Pattern

```mermaid
flowchart LR
    A["Dataset"] --> B["Notebook exploration"]
    B --> C["Preprocessing"]
    C --> D["Model training"]
    D --> E["Evaluation"]
    E --> F["Learning notes / next project extraction"]
```

## Recommended Setup

Because the notebooks cover different libraries and datasets, create an isolated environment before running them:

```bash
python -m venv .venv
.venv\\Scripts\\activate
pip install notebook pandas numpy scikit-learn matplotlib seaborn
```

For deep learning notebooks, install the framework needed by that notebook, such as TensorFlow or PyTorch.

## Current Limitations

- Notebooks are not standardized into one reproducible project structure.
- Some datasets are expected to be available locally.
- There is no shared requirements file because dependency needs vary by notebook.
- Metrics, data provenance, and model cards should be added before using any notebook as a flagship portfolio project.

## Portfolio Upgrade Path

1. Pick the strongest 3 notebooks.
2. Move each into a production-style subfolder or standalone repository.
3. Add dataset source, problem statement, metrics, and model card.
4. Add a clean `src/` pipeline and small Streamlit/FastAPI demo.
5. Add tests for preprocessing and prediction logic.

## Development Workflow

```bash
jupyter notebook
```

## Roadmap

- Add per-notebook metadata table with dataset, algorithm, metric, and status
- Convert strongest notebooks into production-style projects
- Add data-source citations
- Add environment files for grouped notebook families
- Add `docs/model-cards/` for the strongest projects

## License

No license file is currently included. Add a license before reusing or distributing this project.
