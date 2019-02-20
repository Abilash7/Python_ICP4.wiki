Python ICP4

Abilash Pandit

1. Implementing a Naïve Bayes method using scikit-learn library Use iris dataset available in https://umkc.box.com/s/pm3cebmhxpnczi6h87k2lwwiwdvtxyk8Use cross-validation to create training and testing part Evaluate the model on testing part

Objective: The objective of the task1 is to implement Naive Bayes using the scikit-learn library by using the predefined iris dataset.

Approach: Loading the data from a dataset on which we are performing the required operations after the data is loaded, We split the data into two categories namely training data and testing data, will fit the training data in the required model/method, with which we will be testing our accuracy score with leftover data, that is test data.

Parameters: We will be dealing with so many parameters like data set samples and features. Some of the others are testing size which passed to tell how much data is divided for testing and random state which will fix the state in which data is processed.

Conclusion: Therefore the trained data model will be tested with testing data which will show the accuracy of the model.
2. Implementing a linear SVM(Support Vector Machine) method using scikit library 
Objective: To compare the linear SVM method using scikit library with the previous one that is Naive Bayes.

Approach: The approach is similar to the previous one, we divide the data for testing and training and when we define the model for it we will be fit the data using SVM linear method and find the accuracy.

Parameters: The parameters are similar to the previous method, the difference is we send the linear as a parameter for this one and RBF(Radial Basis Function) as a parameter for the next task.

Conclusion: After comparing the results of linear SVM and Naive Bayes, we can conclude that both the methods have got the same accuracy( i.e 96.66666666666667)
3.Using the SVM(Support Vector Machine) with RBF(Radial Basis Function) kernel on the same dataset
Objective: In this approach, we will be fitting the same data set in SVM using the RBF kernel functions, then making some observations on the result.

Approach: The approach is similar to previous models, here we will perform two operations for two models, one with SVM linear and the other with SVM RBF kernel.

Parameters: Similar to the previous one, in SVC function we pass linear for linear SVM and rbf function for rbf kernel.

Conclusion: From the results of task 3, we can conclude that the accuracy of the linear SVM(96.6) is higher than the accuracy of the rbf kernel(90)