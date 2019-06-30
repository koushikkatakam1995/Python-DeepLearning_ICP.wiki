**Submitted by:**

Koushik Katakam – 11


**Goals:**

_The goals of the ICP 7:_

Text processing like unigram, bigram, trigram, tokenization, pos tagging, lemmatization, normalization, entity extraction, language model.

**Technologies Used:**

* Pycharm

**Program 1**

_Extract the following web URL text using Beautiful Soup_

_[https://en.wikipedia.org/wiki/Google](https://en.wikipedia.org/wiki/Google)_  

![](https://github.com/koushikkatakam1995/Python-DeepLearning_ICP/blob/master/ICP7/Documentation/Program1_Code1.JPG)

The class - mw-parser-output is the content of the google wikipedia page.

_Save it in input.txt_

![](https://github.com/koushikkatakam1995/Python-DeepLearning_ICP/blob/master/ICP7/Documentation/Program1_Code2.JPG)

Simple code for just stating the execution and writing the content into the file named input.txt.
![](https://github.com/koushikkatakam1995/Python-DeepLearning_ICP/blob/master/ICP7/Documentation/Program1_Code3.JPG) 

And we are writing the text present inside the url.

**Program 2**

_Apply the following on the text and show output:_

![](https://github.com/koushikkatakam1995/Python-DeepLearning_ICP/blob/master/ICP7/Documentation/Program2_Code1.JPG)

Above are all the libraries required for the following task.

_a. Tokenization_

**Python code:**

![](https://github.com/koushikkatakam1995/Python-DeepLearning_ICP/blob/master/ICP7/Documentation/Program2_Code2.JPG)

**Output of word tokenization:**

![](https://github.com/koushikkatakam1995/Python-DeepLearning_ICP/blob/master/ICP7/Documentation/Program2_Output1.JPG)

**Output of sentence tokenization:**

![](https://github.com/koushikkatakam1995/Python-DeepLearning_ICP/blob/master/ICP7/Documentation/Program2_Output2.JPG)

_b. POS and Lemmatization_

**Python code:**

![](https://github.com/koushikkatakam1995/Python-DeepLearning_ICP/blob/master/ICP7/Documentation/Program2_Code4.JPG)

**Output of POS and Lemmatization**

![](https://github.com/koushikkatakam1995/Python-DeepLearning_ICP/blob/master/ICP7/Documentation/Program2_Output4.JPG)

_c. Stemming_

**Python code:**

![](https://github.com/koushikkatakam1995/Python-DeepLearning_ICP/blob/master/ICP7/Documentation/Program2_Code3.JPG)

**Output of Stemming**

![](https://github.com/koushikkatakam1995/Python-DeepLearning_ICP/blob/master/ICP7/Documentation/Program2_Output3.JPG)


_e. Trigram_

**Python code:**

![](https://github.com/koushikkatakam1995/Python-DeepLearning_ICP/blob/master/ICP7/Documentation/Program2_Code5.JPG)

**Output of Trigram**

![](https://github.com/koushikkatakam1995/Python-DeepLearning_ICP/blob/master/ICP7/Documentation/Program2_Output5.JPG)

_f. Named Entity Recognition_

**Python code:**

![](https://github.com/koushikkatakam1995/Python-DeepLearning_ICP/blob/master/ICP7/Documentation/Program2_Code6.JPG)

**Output of Named Entity Recognition**

![](https://github.com/koushikkatakam1995/Python-DeepLearning_ICP/blob/master/ICP7/Documentation/Program2_Output6.JPG)

**Program 3**

_Change the classifier in the given code to_

![](https://github.com/koushikkatakam1995/Python-DeepLearning_ICP/blob/master/ICP7/Documentation/Program3_Code1.JPG)

Above are all the libraries required for the following task.


_a.  KNeighbors Classifier and see how accuracy changes_

_b. change the tfidf vectorizer to use bigram and see how the accuracy changes_
_TfidfVectorizer(ngram_range=(1,2))_

_c. Put argument stop_words='english' and see how accuracy changes_


![](https://github.com/koushikkatakam1995/Python-DeepLearning_ICP/blob/master/ICP7/Documentation/Program3_Code2.JPG)

Creating the tf-idf vectors for all the above cases.

![](https://github.com/koushikkatakam1995/Python-DeepLearning_ICP/blob/master/ICP7/Documentation/Program3_Code3.JPG)

Fitting different models for the three different tasks.

![](https://github.com/koushikkatakam1995/Python-DeepLearning_ICP/blob/master/ICP7/Documentation/Program3_Code4.JPG)

Creating the test data from the given dataset.

![](https://github.com/koushikkatakam1995/Python-DeepLearning_ICP/blob/master/ICP7/Documentation/Program3_Code5.JPG) 

Validating the test score by using the above metrics.

![](https://github.com/koushikkatakam1995/Python-DeepLearning_ICP/blob/master/ICP7/Documentation/Program3_Code6.JPG)

Validating for Bigrams

![](https://github.com/koushikkatakam1995/Python-DeepLearning_ICP/blob/master/ICP7/Documentation/Program3_Code7.JPG)

Validating for stop words.

![](https://github.com/koushikkatakam1995/Python-DeepLearning_ICP/blob/master/ICP7/Documentation/Program3_Code8.JPG)

Validating using KNN.

**Output:**

![](https://github.com/koushikkatakam1995/Python-DeepLearning_ICP/blob/master/ICP7/Documentation/Program3_Output.JPG)

* The accuracy for Bigrams is decreased as we are increasing the features resulting in overfitting the model, where as when we use the stop words, the model accuracy has increased as the model has deceased its features.

* Among all the models, KNN has gained high accuracy. 



