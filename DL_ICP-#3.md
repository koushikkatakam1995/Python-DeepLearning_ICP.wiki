**Submitted by:**

Koushik Katakam – 11


**Goals:**

_The goals of the DL-ICP 3:_

Sentiment Analysis on the imdb dataset

**Technologies Used:**

* Pycharm

**Program 1:**

_In the code provided there are three mistake which stop the code to get run successfully; find those mistakes and explain why they need to be corrected to be able to get the code run_

The 3 mistakes in the code given are:

1. Input dimensions should be vocab_size
2. Output neurons should be 3 for positive, negative, neutral in the target column of dataset.
3. Output layer activation function should be softmax as it works best for the multi class classification.

**Program 2:**

_Add embedding layer to the model, did you experience any improvement?_

![](https://github.com/koushikkatakam1995/Python-DeepLearning_ICP/blob/master/DL_ICP3/Doumentation/Program_code1.JPG)

After the embedded layer, I have flattened because the output of an embbedding layer is a two dimensional output. In order to compatible for a dense layer we use flatten keyword.

**Results:**

After adding the Embedding layer, the results are as follows:

![](https://github.com/koushikkatakam1995/Python-DeepLearning_ICP/blob/master/DL_ICP3/Doumentation/Program_output1.JPG)

Before adding the Embedding layer:

![](https://github.com/koushikkatakam1995/Python-DeepLearning_ICP/blob/master/DL_ICP3/Doumentation/Program_output4.JPG)

**Program 3:**

_Apply the code on 20_newsgroup data set we worked in the previous classes_

![](https://github.com/koushikkatakam1995/Python-DeepLearning_ICP/blob/master/DL_ICP3/Doumentation/Program_code2.JPG)

**Results:**

![](https://github.com/koushikkatakam1995/Python-DeepLearning_ICP/blob/master/DL_ICP3/Doumentation/Program_output5.JPG)

**Bonus Question:**

_Plot the loss and accuracy using history object_

The plots are as follows:

![](https://github.com/koushikkatakam1995/Python-DeepLearning_ICP/blob/master/DL_ICP3/Doumentation/Program_output2.JPG)
![](https://github.com/koushikkatakam1995/Python-DeepLearning_ICP/blob/master/DL_ICP3/Doumentation/Program_output3.JPG)

