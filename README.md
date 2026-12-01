# Financial Fraud Detection Model

## Project Overview
This project focuses on building a machine learning classification model to accurately identify fraudulent transactions. The primary goal is to develop a robust system that maximizes the detection of actual fraud (high recall) while keeping false alarms to a minimum.

## Objective
* Perform exploratory data analysis (EDA).
* Prepare and preprocess the financial transaction dataset.
* Develop and compare multiple Machine Learning models.
* Evaluate model performance using appropriate classification metrics.
* Identify the model with the most suitable performance for fraud detection.

## Model Experiments
Several classification models were explored to identify fraudulent transactions:

* **Logistic Regression**
* **Decision Tree**
* **Random Forrest**
* **XGBoost**

The models were compared using evaluation measures suited to the highly imbalanced dataset, rather than relying on accuracy alone. It identifies the **Decision Tree Classifier** as the best model, with a precision of **0.9970**, recall of **0.9988**, and F1-score of **0.9979**.

These results indicate strong performance in identifying fraud while maintaining a balance between precision and recall. It mentions addressing class imbalance, but the specific technique is still a placeholder.

## Dataset
* **Source:** https://www.kaggle.com/datasets/mosapabdelghany/credit-card-fraud-detection
* **Description:** Content The dataset contains transactions made by credit cards in September 2013 by European cardholders. This dataset presents transactions that occurred in two days, where we have 492 frauds out of 284,807 transactions. The dataset is highly unbalanced, the positive class (frauds) account for 0.172% of all transactions.

  It contains only numerical input variables which are the result of a PCA transformation. Unfortunately, due to confidentiality issues, we cannot provide the original features and more background information about the data. Features V1, V2, … V28 are the principal components obtained with PCA, the only features which have not been transformed with PCA are 'Time' and 'Amount'. Feature 'Time' contains the seconds elapsed between each transaction and the first transaction in the dataset. The feature 'Amount' is the transaction Amount, this feature can be used for example-dependant cost-sensitive learning. Feature 'Class' is the response variable and it takes value 1 in case of fraud and 0 otherwise.

  Given the class imbalance ratio, we recommend measuring the accuracy using the Area Under the Precision-Recall Curve (AUPRC). Confusion matrix accuracy is not meaningful for unbalanced classification.

## Tech Stack
* **Language:** Python
* **Data Manipulation & Analysis:** Pandas, NumPy
* **Data Visualization:** Seaborn, Matplotlib
* **Machine Learning:** Scikit-Learn

## Methodology
1. **Data Cleaning & Preprocessing:** * Handled missing values and performed data type optimization.
   * Addressed class imbalance using techniques like [sebutkan jika ada, misal: SMOTE / Undersampling].
2. **Exploratory Data Analysis (EDA):** * Analyzed feature distributions and correlations using Seaborn visualizations.
3. **Modeling:** * Developed and compared multiple classification algorithms to find the best fit for the data. Models tested include:
     * K-Nearest Neighbors (KNN)
     * Decision Trees
     * Naive Bayes
4. **Evaluation:** * Assessed models focusing on metrics suitable for imbalanced datasets rather than relying solely on standard accuracy.

## Key Results
* **Best Model:** Decision Tree Classifier
* **Performance Metrics:**
  * **Precision:** 0.9970
  * **Recall:** 0.9988
  * **F1-Score:** 0.9979

## Evaluation 
Based on the scoring summary table and confusion matrices, the evaluation metrics confirm that the Decision Tree outperforms all other models across every key performance indicator.

The Decision Tree achieved the highest Accuracy (99.79%) and F1-Score (0.9979), demonstrating an exceptionally robust balance between precision and recall. Specifically, its top-tier Recall of 99.88% means it successfully identifies almost all fraudulent transactions, minimizing missed cases (only 93 missed) and drastically reducing risk exposure (financial loss). Simultaneously, its Precision of 99.70% ensures that genuine transactions are rarely misclassified, minimizing operational friction and maintaining a seamless user experience with only 266 false positives.

While XGBoost delivers strong, competitive results with an F1-Score of 99.42%, it still falls slightly short of the Decision Tree in efficiency. Meanwhile, Logistic Regression lags significantly behind with a lower Accuracy (94.40%) and Recall (91.40%), making it unsuitable for this high-stakes fraud detection task due to the high volume of undetected fraud.

## How to Run
1. Clone this repository: `git clone https://github.com/fzkmdly/Financial-Fraud-Detection/`
2. Open the Jupyter Notebook: `FraudDetectionv2.ipynb`
3. Run the cells sequentially to reproduce the analysis and model training.
