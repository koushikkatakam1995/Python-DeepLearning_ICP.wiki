**Submitted by:**

Koushik Katakam – 11


**Goals:**

_The goals of the DL-ICP 5:_

Sentiment Analysis on the Twitter dataset

1. Basics of LSTM

2. Types of RNN

3. Use case: Sentiment Analysis on the Twitter dataset

**Technologies Used:**

* Pycharm

**Program 1:**

_Save the model and use the saved model to predict on new text data (ex, “A lot of good things are happening. We are respected again throughout the world, and that's a great thing.@realDonaldTrump”)_

To perform this task, I have followed the following steps 

**1. Save the Model**

![](https://github.com/koushikkatakam1995/Python-DeepLearning_ICP/blob/master/DL_ICP5/Documentation/Program1_Code1.JPG)

First serialize the model to YAML which enocdes the pckl file and H5 file extensions to human readable formats so that we can understand what exactly is happening. 

**2. Load the model**

![](https://github.com/koushikkatakam1995/Python-DeepLearning_ICP/blob/master/DL_ICP5/Documentation/Program1_Code2.JPG)

After saving the model with h5 extension, load the model so that it will be easier and requires less time for execution as all the weights and model is finalized.

**3. Predict the sentiment**

![](https://github.com/koushikkatakam1995/Python-DeepLearning_ICP/blob/master/DL_ICP5/Documentation/Program1_Code3.JPG) 

Initially, pre-process the data in the given new string and then predict its sentiment. And here are the results. 

![](https://github.com/koushikkatakam1995/Python-DeepLearning_ICP/blob/master/DL_ICP5/Documentation/Program1_Output1.JPG) 

**Integer encoding: 0 - Negative, 1 - Neutral, 2 - Positive.**

**Program 2:**

_Apply GridSearchCV on the source code provided in the class_

Gridsearch CV generally auto-tunes the hyper parameters and gives the result which combination of hyperparameters has given best accuracy.

![](https://github.com/koushikkatakam1995/Python-DeepLearning_ICP/blob/master/DL_ICP5/Documentation/Program2_Code1.JPG)

* As we are performing classification, we use Keras Classifier. 
* We have taken 2 hyperparameters, namely batch size and epochs.

**Results:**

![](https://github.com/koushikkatakam1995/Python-DeepLearning_ICP/blob/master/DL_ICP5/Documentation/Program2_Output1.JPG)

**Program 3:**

_Apply the code on spam dataset available in the source code (text classification on the spam.csv data set)_

Just change the dataset for this question which is as follows.

![](https://github.com/koushikkatakam1995/Python-DeepLearning_ICP/blob/master/DL_ICP5/Documentation/Program3_Code1.JPG)

**Results:**

![](https://github.com/koushikkatakam1995/Python-DeepLearning_ICP/blob/master/DL_ICP5/Documentation/Program3_Output1.JPG)

**Bonus Question:**

_Visualize Loss and Accuracy on the Tensorboard_

![](https://github.com/koushikkatakam1995/Python-DeepLearning_ICP/blob/master/DL_ICP5/Documentation/Bonusquestion_Code.JPG)

**Results:**

![](https://github.com/koushikkatakam1995/Python-DeepLearning_ICP/blob/master/DL_ICP5/Documentation/Bonusquestion_Output.JPG)