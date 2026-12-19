# Predictive Modeling Using Machine Learning

**Author:** N.Keerthika  
**Internship:** Thiranex Internship

## Project overview
This project uses supervised machine learning to predict the wine cultivar class from measured chemical properties. It compares Decision Tree and Random Forest classifiers and evaluates their performance using accuracy, a classification report, a confusion matrix, and multiclass ROC curves.

## Dataset
The project uses the Wine recognition dataset distributed with scikit-learn. It contains 178 observations, 13 numeric chemical features, and 3 target classes. The included `data/wine_dataset.csv` is the dataset used by the notebook. It is not personal or user-specific data.

Dataset reference: scikit-learn documentation — https://scikit-learn.org/stable/modules/generated/sklearn.datasets.load_wine.html

## Project structure
```text
Predictive_Modeling_ML_Thiranex/
├── data/
│   └── wine_dataset.csv
├── notebooks/
│   └── predictive_modeling.ipynb
├── outputs/
│   ├── confusion_matrix.png
│   ├── model_comparison.csv
│   └── roc_curves.png
├── project_summary.txt
├── README.md
└── requirements.txt
```

## Algorithms
- Decision Tree Classifier
- Random Forest Classifier

## Evaluation
The dataset is split into 80% training data and 20% testing data using a fixed random seed and stratification. The notebook reports test accuracy and class-wise precision, recall, and F1-score. It also displays a confusion matrix and one-vs-rest ROC curves.

## Run the project
1. Install Python 3.9 or later.
2. Open a terminal in the project folder.
3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
4. Start Jupyter:
   ```bash
   jupyter notebook
   ```
5. Open `notebooks/predictive_modeling.ipynb` and run all cells.

## Expected outcome
A trained classifier that predicts one of the three wine classes from its chemical measurements, together with model comparison and evaluation visualizations.

## Notes
The reported results are based on a reproducible train/test split. Accuracy is not a guarantee of performance on unseen datasets from different sources. Further validation is recommended before deployment.
