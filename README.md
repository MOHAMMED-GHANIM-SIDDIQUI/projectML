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
| Regression | `ML_Project_Gold_Price_Prediction.ipynb`, `ML_Project_House_Price_Prediction.ipynb`, `ML_Project_Car_Price_Prediction.ipynb`, `ml_task_housing.ipynb` |
| Classification | `ML_Project_Diabetes_Prediction.ipynb`, `ML_Project_Heart_Disease_Prediction.ipynb`, `ML_Project_Loan_Status_Prediction.ipynb`, `ML_Project_Wine_Quality_Prediction.ipynb`, `ML_PROJECT_Autism_Preidiction.ipynb`, `ML_PROJECT_Rainfall_Prediction.ipynb` |
| NLP | `ML_Project_Fake_News_Prediction.ipynb`, `DL_Project_IMDB_reviews_Sentiment_Analysis_LSTM.ipynb` |
| Computer Vision | `Plant_Disease_Prediction_CNN_Image_Classifier.ipynb`, `DL_Project_face_Mask_Detection_using_CNN.ipynb`, `OCR.ipynb` |
| Customer Analytics | `Customer_Churn_Prediction_using_ML.ipynb` |
| RAG | `RAG_CONSTITUTION.ipynb` |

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
2. Move each into its own repository or subfolder.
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

## License

No license file is currently included. Add a license before reusing or distributing this project.
