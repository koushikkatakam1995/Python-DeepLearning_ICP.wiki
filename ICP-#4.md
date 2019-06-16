**Submitted by:**

Koushik Katakam – 11


**Goals:**

_The goals of the ICP 4:_

* Classification algorithms. 
* Scikit learn. 
* Advanced concept related to machine learning algorithm like overfitting, underfitting, cross validation, evaluation for clustering methods


**Technologies Used:**

* Pycharm

**Program 1**

_find the correlation between ‘survived’(target column) and ‘sex’ column for the Titanic use case in class. Do you think we should keep this feature?_

Results:
![](https://github.com/koushikkatakam1995/Python-DeepLearning_ICP/blob/master/ICP4/Documentation/Program1_Output.JPG)

The above results show that the female ratio of survival is high compared to male. So, this clearly shows that the female have higher chance of survival. This feature is thus important and has to be kept in future.

**Program 2**

**1.Implementing Naïve Bayes method using scikit-learn libraryUse dataset available in [https://umkc.box.com/s/ea6wn1cidukan67t02j60nmp1ljln3kd](https://umkc.box.com/s/ea6wn1cidukan67t02j60nmp1ljln3kd)**

![](https://github.com/koushikkatakam1995/Python-DeepLearning_ICP/blob/master/ICP4/Documentation/Program2_Code_1.JPG)

_From the code, I used the link above to download the glass dataset and load the dataset in Python. Then, set x and y for preparing the training._

**2.Use train_test_split to create training and testing part**

![](https://github.com/koushikkatakam1995/Python-DeepLearning_ICP/blob/master/ICP4/Documentation/Program2_Code_2.JPG)

_I imported the train_test_split from sklearn.model_selection to do the splitting of data, and set test size is 0.2, which means that the training data size is 0.8 of all. I also print the data shape._

**3.Evaluate the model on testing part**
![](https://github.com/koushikkatakam1995/Python-DeepLearning_ICP/blob/master/ICP4/Documentation/Program2_Code_3.JPG)

_Based on the question requirement, I used Naive bayes to train the glass data, and evaluate the model on testing dataset. The results are as below:_
![](https://github.com/koushikkatakam1995/Python-DeepLearning_ICP/blob/master/ICP4/Documentation/Program2_Output.JPG)


**Program 3**

**1.Implementing Linear SVM method using scikit-learn library**

**Use same dataset**

![](https://github.com/koushikkatakam1995/Python-DeepLearning_ICP/blob/master/ICP4/Documentation/Program3_Code_1.JPG)

_From the code, I used the link above to download the glass dataset and load the dataset in Python. Then, set x and y for preparing the training._

**2.Use train_test_split to create training and testing part**

![](https://github.com/koushikkatakam1995/Python-DeepLearning_ICP/blob/master/ICP4/Documentation/Program3_Code_2.JPG)

_I imported the train_test_split from sklearn.model_selection to do the splitting of data, and set test size is 0.2, which means that the training data size is 0.8 of all. I also print the data shape._

**3.Evaluate the model on testing part**
![](https://github.com/koushikkatakam1995/Python-DeepLearning_ICP/blob/master/ICP4/Documentation/Program3_Code_3.JPG)

_Based on the question requirement, I used Linear SVM to train the glass data, and evaluate the model on testing dataset. The results are as below:_
![](https://github.com/koushikkatakam1995/Python-DeepLearning_ICP/blob/master/ICP4/Documentation/Program3_Output.JPG)

So, compare the result with the Naive Bayes in the first question, the SVM got better accuracy.
The reason is pretty simple and obvious. Because SVM is stronger for snippets than for longer documents.

**Program 4**

**1.Implementing RBF Kernel method using scikit-learn library**

**Use same dataset**

**2.Use train_test_split to create training and testing part**

_All this process is done same as above._

**3.Evaluate the model on testing part**
![](https://github.com/koushikkatakam1995/Python-DeepLearning_ICP/blob/master/ICP4/Documentation/Program4_Code.JPG)

_Based on the question requirement, I used RBF Kernel to train the glass data, and evaluate the model on testing dataset. The results are as below:_
![](https://github.com/koushikkatakam1995/Python-DeepLearning_ICP/blob/master/ICP4/Documentation/Program4_Output.JPG)

****How the result changed?****

The accuracy of Linear SVM is 0.4 where as the accuracy of SVM using RBF Kernel SVM is 0.58 which increased as because the linear SVM generally separates the data in a linear manner where as the RBF kernel generally separates the data in higher dimensions and then seperates the data linearly.