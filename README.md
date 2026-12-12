# Student Performance Prediction

## Project Overview

This project uses **Machine Learning** to predict a student's
mathematics score based on selected demographic and academic
information. It explores the Student Performance dataset and applies a
**Support Vector Regression (SVR)** model from Scikit-learn.

The main objective is to understand the dataset, prepare categorical
features for modelling, scale the input variables, and train a
regression model to estimate mathematics performance.

## Repository Contents

  -----------------------------------------------------------------------
  File                                Description
  ----------------------------------- -----------------------------------
  `SVM_HM.ipynb`                      Jupyter/Google Colab notebook
                                      containing data exploration,
                                      preprocessing, visualisation, and
                                      SVR model training.

  `StudentsPerformance.csv`           Dataset containing student
                                      demographic information and
                                      examination scores.
  -----------------------------------------------------------------------

## Dataset

The notebook uses the `StudentsPerformance.csv` dataset, which contains
**1,000 records** and the following original columns:

-   `gender`
-   `race/ethnicity`
-   `parental level of education`
-   `lunch`
-   `test preparation course`
-   `math score`
-   `reading score`
-   `writing score`

In the notebook, `race/ethnicity` is removed before modelling. The
categorical variables retained for the model are encoded into numerical
values.

### Prediction Target

The target variable is **`math score`**. The remaining selected columns
are used as input features, including reading and writing scores.

## Workflow

1.  **Load the dataset** using Pandas.
2.  **Explore the data** using dataset information, summary statistics,
    and visualisations.
3.  **Prepare the features** by removing the `race/ethnicity` column and
    encoding categorical columns (`gender`,
    `parental level of education`, `lunch`, and
    `test preparation course`) with `LabelEncoder`.
4.  **Define X and y**:
    -   `X`: all selected columns except `math score`
    -   `y`: `math score`
5.  **Split the data** into training and testing sets using a 70/30
    split (`test_size=0.3`, `random_state=42`).
6.  **Scale the features** using `StandardScaler`. The scaler is fitted
    on the training data and then applied to the test data.
7.  **Train the model** using Scikit-learn's `SVR` (Support Vector
    Regression).

## Technologies and Libraries

-   Python
-   Pandas
-   NumPy
-   Matplotlib
-   Seaborn
-   ydata-profiling
-   Scikit-learn
-   Jupyter Notebook / Google Colab

## Getting Started

### 1. Clone the repository

``` bash
git clone https://github.com/ziux-06/Student-Performance.git
cd Student-Performance
```

### 2. Install the dependencies

``` bash
pip install pandas numpy matplotlib seaborn scikit-learn ydata-profiling
```

### 3. Run the notebook

Open `SVM_HM.ipynb` using Jupyter Notebook or upload it to Google Colab.

Make sure `StudentsPerformance.csv` is available in the notebook's
working directory. If running locally, update the CSV path in the
notebook as needed (the current notebook references
`/content/StudentsPerformance.csv`, a Google Colab path).

Run the notebook cells in order.

## Model

The project uses **Support Vector Regression (SVR)** to predict a
continuous numerical value: the student's mathematics score.

The notebook uses: - A 70% training / 30% testing split. -
`StandardScaler` for feature scaling. - `SVR()` from `sklearn.svm`.

No performance metric or final accuracy is stated here because the
repository's documented workflow should be evaluated using the outputs
from a fresh run of the notebook.

## Notes and Possible Improvements

-   Use a fitted preprocessing pipeline so that the same encoders and
    scaler can be applied consistently to new student records.
-   Consider one-hot encoding nominal categories instead of assigning
    them arbitrary integer values with `LabelEncoder`.
-   Evaluate the regression model with MAE, MSE/RMSE, and R².
-   Compare SVR with baseline models such as Linear Regression, Decision
    Tree Regressor, and Random Forest Regressor.
-   Avoid using examination scores as predictors if the intended use
    case is to predict performance before those exams take place.

## Author

**ziux-06**

GitHub: https://github.com/ziux-06

## License

No license file is currently listed in the repository. Add a `LICENSE`
file if you want to specify how others may use, modify, or distribute
this project.
