# Siva Sameer Krishna. Yarlagadda

# Class ID: 36

## 1. Classification

We have known labels and finding how good a classifier is predicting them.

adult.csv dataset is used to implement Classification algorithms.

### a. Naive Bayes: 

Dataset is loaded and few columns are renamed.

Few columns which are of String type are convert to indices with StringIndexer(). 

StringIndexer() creates a new column with values as indices instead of strings.

So actual columns with string type are deleted from data.

naive Bayes classifier is constructed by specifying the features and target columns.

Train size is taken as 0.6 and test size as 0.4.

Naive bayes model is evaluated for accuracy and other classification metrics.


![](https://github.com/sameer999/Big-Data-Programming/blob/master/Module2_ICP7/Documentation/naive_bayes_1.JPG)

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Module2_ICP7/Documentation/naive_bayes_2.JPG)

**Output:**

Classification metrics like Accuracy, Precision, recall, F-score, Confusion matrix are displayed.

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Module2_ICP7/Documentation/naive_bayes_output1.JPG)

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Module2_ICP7/Documentation/naive_bayes_output2.JPG)

### b. Decision Trees:

Dataset is loaded and few columns are renamed.

Few columns which are of String type are convert to indices with StringIndexer(). 

StringIndexer() creates a new column with values as indices instead of strings.

So actual columns with string type are deleted from data.

Decision tree classifier is constructed by specifying the features and target columns.

Train size is taken as 0.6 and test size as 0.4.

Decision tree model is evaluated for accuracy and other classification metrics.

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Module2_ICP7/Documentation/decision_trees_1.JPG)

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Module2_ICP7/Documentation/decision_trees_2.JPG)

**Output:**

Classification metrics like Accuracy, Precision, recall, F-score, Confusion matrix are displayed.

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Module2_ICP7/Documentation/decision_trees_output1.JPG)

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Module2_ICP7/Documentation/decision_trees_output2.JPG)

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Module2_ICP7/Documentation/decision_trees_output3.JPG)

### c. Random forests:

Dataset is loaded and few columns are renamed.

Few columns which are of String type are convert to indices with StringIndexer(). 

StringIndexer() creates a new column with values as indices instead of strings.

So actual columns with string type are deleted from data.

Random Forest classifier is constructed by specifying the features and target columns.

Train size is taken as 0.6 and test size as 0.4.

Random forest model is evaluated for accuracy and other classification metrics.

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Module2_ICP7/Documentation/random_forests_1.JPG)

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Module2_ICP7/Documentation/random_forests_2.JPG)

**Output:**

Classification metrics like Accuracy, Precision, recall, F-score, Confusion matrix are displayed.

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Module2_ICP7/Documentation/random_forests_output1.JPG)

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Module2_ICP7/Documentation/random_forests_output2.JPG)

## Random Forests have got the best accuracy than remaining 2 algorithms used above.

## 2. Clustering

Clustering involves dealing with data having unknown labels and it groups the data according the similarity of feature columns.

diabetic_data.csv dataset is used to implement clustering technique.

### K-means:

K-means model is created with K as 2. Cluster centers for both clusters are displayed.

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Module2_ICP7/Documentation/k-means.JPG)

## 3. Regression

Regression can be applied to data with known labels and to predict a numeric value.

car.csv is used to implement regression algorithms.

### a. Linear Regression:

Dataset is loaded and columns are renamed.

Features are selected and Linear regressor model is created.

Linear regressor model is evaluated by calculating RMSE, R2 score.

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Module2_ICP7/Documentation/linear_regression.JPG)

**Output:**

RMSE, R2 scores are displayed along with residuals and number of iterations.

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Module2_ICP7/Documentation/linear_regression_output1.JPG)

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Module2_ICP7/Documentation/linear_regression_output2.JPG)

### b. Logistic Regression:

Dataset is loaded and columns are renamed.

Features are selected and Logistic regressor model is created.

Logistic regressor model is evaluated .

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Module2_ICP7/Documentation/logistic_regression.JPG)

**Output:**

Intercepts and coefficients are displayed as output.

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Module2_ICP7/Documentation/logistic_regression_output.JPG)



