# Titanic Survival Prediction

## Project Overview
This project predicts whether a passenger survived the Titanic disaster using machine learning classification algorithms.

The goal is to understand passenger survival patterns, perform exploratory data analysis (EDA), preprocess data, engineer useful features, train classification models, and generate predictions for the Kaggle competition.

## Dataset
Source: [Kaggle - Titanic: Machine Learning from Disaster](https://www.kaggle.com/competitions/titanic)

The dataset contains passenger information such as:
- Age
- Sex
- Passenger class
- Fare
- Number of siblings and spouses
- Number of parents and children
- Embarkation port

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Project Workflow
1. Data loading and inspection
2. Exploratory Data Analysis (EDA)
3. Missing value treatment
4. Data preprocessing
5. Feature selection
6. Model training
7. Model evaluation and comparison
8. Final test predictions
9. Kaggle submission file generation

## Models Evaluated

| Model | Validation Accuracy |
|---|---:|
| Logistic Regression | 80.45% |
| Random Forest | 79.89% |
| Gradient Boosting | 78.77% |

The validation set contained 179 passengers. Logistic Regression achieved the highest accuracy among the three evaluated models.

**Note:** These are local validation results, not Kaggle leaderboard scores.

## Project Structure

```text
titanic_competition/
├── titanic.ipynb
├── data/
│   ├── train.csv
│   ├── test.csv
│   └── gender_submission.csv
├── submission/
│   └── submission.csv
├── README.md
├── requirements.txt
└── .gitignore
```

## How to Run
1. Clone this repository.
2. Install the required Python libraries.
3. Open `titanic.ipynb` in Jupyter Notebook.
4. Run all notebook cells.

## Outcome
Built a complete beginner-level machine learning classification workflow, from exploratory data analysis to generating predictions for a Kaggle competition.