Here we will discuss the methods we used in the supervised learning part. 

# Logistic Regression 
Logistic regression is a classification algorithm used to assign observations to a discrete set of classes. It transforms its output using the logistic sigmoid function to return a probability value which can then be mapped to two or more discrete classes. The function maps any real value into another value between 0 and 1.
When working with our data that accumulates to a binary separation, we want to classify our observations as the customer “will churn” or “won’t churn”. A logistic Regression determines the probability of belonging in one or the other group. The model predicts relationships between the target feature churn and the remaining features to apply probabilistic calculations for determining which class the customer should belong to.

Source: [towards data science](https://towardsdatascience.com/predicting-customer-churn-using-logistic-regression-c6076f37eaca), [Logistic regression](https://ml-cheatsheet.readthedocs.io/en/latest/logistic_regression.html) 

# KNN
The k-nearest neighbors algorithm (KNN) is a non-parametric method used for classification and regression. In both cases, the input consists of the k closest training examples in the feature space. The output depends on whether k-NN is used for classification or regression. In general, KNN is used for Classification Problems.
It works to classify new data based on its proximity to K-neighbors (training data).  In k-NN classification, the output is a class membership. An object is classified by a plurality vote of its neighbors, with the object being assigned to the class most common among its k nearest neighbors. If k = 1, then the object is simply assigned to the class of that single nearest neighbor.

Source: [Medium](https://medium.com/datadriveninvestor/k-nearest-neighbors-in-python-hyperparameters-tuning-716734bc557f), [Wikipedia](https://en.wikipedia.org/wiki/K-nearest_neighbors_algorithm)