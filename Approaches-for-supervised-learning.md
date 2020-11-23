# Model Application
## Logistic Regression
Used as base model. After the hyperparameter tuning we used it in stacking and voting classifier as well. [Find the Notebook](https://github.com/jb-ds2020/nf-ds3-capstone-churn-prevention/blob/main/ml-modelle/LogReg_Tuning.ipynb)

**Strengths:**
* Simple
* Outputs well-calibrated probabilities
* Used as a benchmark model to measure performance

**Weaknesses:**
* Over-fit on the training set
* Does not work well on high dimensions
* Non linear problems can't be solved

## KNN: K-Nearest Neighbors
Was used and tuned on precision to improve the voting classifier. [Find the Notebook](https://github.com/jb-ds2020/nf-ds3-capstone-churn-prevention/blob/main/ml-modelle/KNN_Tuning.ipynb)

**Strengths:**
* No training period
* Data can be added seamlessly
* Simple to understand and interpret

**Weaknesses:**
* Does not work well on large datasets
* Need feature scaling
* Does not work well on high dimensions
* Sensitiv to noisy data

## Support Vector Machines (SVM)
We tried to tune a SVM on precision, but as we expected it was a big problem to classify this amount of data. [Find the Notebook](https://github.com/jb-ds2020/nf-ds3-capstone-churn-prevention/blob/main/ml-modelle/SVM_Tuning.ipynb)

**Strengths:**
* Effective in high dimensional spaces, or when there are a lot of features.
* Kernel functions can be used to adapt to different cases, and can be completely customized if needed. Thus SVMs are versatile.

**Weaknesses:**
* Doesn't perform well with large datasets.
* Doesn't directly provide probability estimates.

## Ensamble method: Random Forest
Random Forest was the best classifier we used. We tuned one on recall and one on precision and used both in the stacking and voting classifier. [Find the Notebook](https://github.com/jb-ds2020/nf-ds3-capstone-churn-prevention/blob/main/ml-modelle/RandomForest_Tuning.ipynb)

**Strengths:**
* Runtimes are quite fast, and they are able to deal with unbalanced and missing data.
* Doesn't require much data pre-processing, and can handle data which hasn't been normalized, or encoded for Machine Learning Suitability.
* Combines many "weak learners" to one "strong learner"

**Weaknesses:**
* They may over-fit data sets that are particularly noisy

## Ensamble method: XGBoost
Was used in stacking and voting classifier. So it is similar to Random Forest the scores were great as well. We trained it on recall. [Find the Notebook](https://github.com/jb-ds2020/nf-ds3-capstone-churn-prevention/blob/main/ml-modelle/XGBoost_Tuning.ipynb)

**Strength:**
* Regularization: XGBoost has in-built L1 (Lasso Regression) and L2 (Ridge Regression) regularization which prevents the model from overfitting. That is why, XGBoost is also called regularized form of GBM (Gradient Boosting Machine).
* Parallel Processing: XGBoost utilizes the power of parallel processing and that is why it is much faster than GBM. It uses multiple CPU cores to execute the model.
* Handling Missing Values: XGBoost has an in-built capability to handle missing values. When XGBoost encounters a missing value at a node, it tries both the left and right hand split and learns the way leading to higher loss for each node. It then does the same when working on the testing data.
* Cross Validation: XGBoost allows user to run a cross-validation at each iteration of the boosting process and thus it is easy to get the exact optimum number of boosting iterations in a single run. This is unlike GBM where we have to run a grid-search and only a limited values can be tested.
* Effective Tree Pruning: A GBM would stop splitting a node when it encounters a negative loss in the split. Thus it is more of a greedy algorithm. XGBoost on the other hand make splits upto the max_depth specified and then start pruning the tree backwards and remove splits beyond which there is no positive gain.

**Weaknesses:**
* Hard to tune.