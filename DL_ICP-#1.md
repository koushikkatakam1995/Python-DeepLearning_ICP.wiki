**Submitted by:**

Koushik Katakam – 11


**Goals:**

_The goals of the DL-ICP 1:_

Keras Basics, Tensorflow

**Technologies Used:**

* Pycharm

**Program 1:**

_Use the use case in the class:_

_a.Add more Dense layer to the existing code and check how the accuracy changes._

![](https://github.com/koushikkatakam1995/Python-DeepLearning_ICP/blob/master/DL_ICP1/Documentation/Program1_Code1.JPG)

In the above code, I have added a few hidden layers and tried testing it with the different activation functions.

**Output:**

![](https://github.com/koushikkatakam1995/Python-DeepLearning_ICP/blob/master/DL_ICP1/Documentation/Program1_Output.JPG)

Here is the output of the above code in which the accuracy got reduced. Initially, with one hidden layer, the accuracy was about 66%. When multiple hidden layers are added, the accuracy reduced.

**Program 2:**

_Change the data source to Breast Cancer dataset * available in the source folder and make required changes_

**Dataset Link:** [https://github.com/koushikkatakam1995/Python-DeepLearning_ICP/blob/master/DL_ICP1/Source/Breas%20Cancer.csv](https://github.com/koushikkatakam1995/Python-DeepLearning_ICP/blob/master/DL_ICP1/Source/Breas%20Cancer.csv)

The Breast cancer dataset is designated to predict if the patient has Malignant(M) or Benign(B).

**Importing required libraries:**

![](https://github.com/koushikkatakam1995/Python-DeepLearning_ICP/blob/master/DL_ICP1/Documentation/Program2_Code1.JPG)

**Creating features and Target:**

![](https://github.com/koushikkatakam1995/Python-DeepLearning_ICP/blob/master/DL_ICP1/Documentation/Program2_Code2.JPG)

Here as the target label is either M or B, so we are using label encoder function to convert them into numeric features.

**Splitting the data and fitting the model:**

![](https://github.com/koushikkatakam1995/Python-DeepLearning_ICP/blob/master/DL_ICP1/Documentation/Program2_Code3.JPG)

Here the number of input dimensions are 29 and we have given 30 neurons to the first hidden layer, with an activation function Relu, then an output layer with 1 neuron.

**Calculation of Metrics:**

![](https://github.com/koushikkatakam1995/Python-DeepLearning_ICP/blob/master/DL_ICP1/Documentation/Program2_Code4.JPG)

**Output:**

![](https://github.com/koushikkatakam1995/Python-DeepLearning_ICP/blob/master/DL_ICP1/Documentation/Program2_Output.JPG)






