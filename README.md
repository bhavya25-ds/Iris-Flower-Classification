# 🌸 Iris Flower Classification

The Iris dataset is a classic multi-class classification problem — three flower species, four features, and a clean enough dataset to focus entirely on model comparison and tuning fundamentals. Built this to practice cross-validation, GridSearchCV, and PCA in a controlled setting before applying them to messier real-world data.

## ✨ What I Did and Why
* **Multi-Model Cross Validation:** Compared Logistic Regression, Random Forest, and SVC using K-Fold cross-validation. SVC came out on top — it handles small, well-separated datasets better than tree-based methods.
* **GridSearchCV Hyperparameter Tuning:** Tuned SVC's C parameter instead of guessing. Found C=0.5 works best — lower regularization wasn't needed given how cleanly the classes separate.
* **PCA Dimensionality Reduction:** Applied PCA with a 99% variance threshold. Kept 2 components, which confirmed the data is already low-dimensional. Used it as a learning exercise rather than a performance boost here.
* **MinMax Scaling:** Scaled features before SVC — distance-based models are sensitive to feature magnitude, so this is non-negotiable.
* **Confusion Matrix Visualization:** Used ConfusionMatrixDisplay with species names (not just 0/1/2) to make misclassification patterns actually readable.

## 🛠️ Tech Stack
* **Language:** Python 3.13
* **Data Analytics:** Pandas, NumPy
* **Data Visualization:** Seaborn, Matplotlib
* **Machine Learning:** Scikit-Learn (SVC, RandomForestClassifier, LogisticRegression, GridSearchCV, PCA, MinMaxScaler)
* **Dataset:** sklearn built-in Iris dataset — 150 samples, 3 classes (Setosa, Versicolour, Virginica), 4 features

## 🚀 Setup
1. Clone the repo.
2. Install dependencies: `pip install pandas numpy matplotlib seaborn scikit-learn`
3. Run `Iris.ipynb` cell by cell.
4. Find predictions in `Predictions_train.csv` and `Predictions_test.csv`.

## 📊 Results
* **Best Model:** SVC with C=0.5
* **Train Accuracy:** 97.5% · **Test Accuracy:** 100%
* **Key Observation:** 100% test accuracy here isn't suspicious — Iris is a small, clean, well-separated dataset, and Setosa is linearly separable from the other two species. Versicolour and Virginica do overlap slightly, but SVC with the right C handles it. The result reflects the dataset's nature, not overfitting.

## ⚠️ Limitations
* Iris is a toy dataset — these results don't transfer to real classification problems with noise and imbalance.
* 30-sample test set means accuracy numbers have high variance. A single misclassification would drop it to ~96.7%.
