# 🌸 Iris Flower Classification

Iris flower species classification using SVC, Random Forest and Logistic Regression with cross-validation, GridSearchCV hyperparameter tuning and PCA dimensionality reduction.

## ✨ Features
* **Multi-Model Cross Validation:** Compares Logistic Regression, Random Forest, and SVC using K-Fold cross validation to identify the best performing algorithm.
* **Hyperparameter Tuning:** Uses GridSearchCV to find the optimal C parameter for the SVC model across multiple values.
* **PCA Dimensionality Reduction:** Applies Principal Component Analysis retaining 99% variance threshold, automatically determining the optimal number of components.
* **MinMax Scaling:** Normalizes all features to a 0-1 range before model training to ensure fair distance-based classification.
* **Confusion Matrix Visualization:** Evaluates misclassifications visually using ConfusionMatrixDisplay with named species labels.

## 🛠️ Tech Stack
* **Language:** Python 3.13
* **Data Analytics:** Pandas, NumPy
* **Data Visualization:** Seaborn, Matplotlib
* **Machine Learning:** Scikit-Learn (SVC, RandomForestClassifier, LogisticRegression, GridSearchCV, PCA, MinMaxScaler)
* **Dataset:** sklearn built-in Iris dataset

## 🚀 Setup
1. Clone the repo.
2. Install dependencies: `pip install pandas numpy matplotlib seaborn scikit-learn`
3. Run Iris.ipynb cell by cell.
4. Find predictions in Predictions_train.csv and Predictions_test.csv!

## 📊 Results
* **Best Model:** SVC with C=0.5
* **Train Accuracy:** 97.5%
* **Test Accuracy:** 100%
* **Key Observation:** Setosa is perfectly separable from the other two species. Versicolour and Virginica show slight overlap, though the model classified all test samples correctly.
