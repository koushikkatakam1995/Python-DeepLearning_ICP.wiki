**Submitted by:**

Koushik Katakam – 11


**Goals:**

_The goals of the DL-ICP 1:_

Keras Basics, Tensorflow

**Technologies Used:**

* Pycharm

Initially, the dataset described for this ICP is MNIST dataset, which is a handwritten dataset. It consists of hand written digits. The neural network consists of 10 output neurons as the digits in the dataset are from 0 to 9. 

**Program 1:**

_using the history object in the source code, plot the loss and accuracy for both training data and validation data. (try to analyze if the model had the overfitting or not?)_

**Program Code:**

![](https://github.com/koushikkatakam1995/Python-DeepLearning_ICP/blob/master/DL_ICP2/Documentation/Program_Code5.JPG)

![](https://github.com/koushikkatakam1995/Python-DeepLearning_ICP/blob/master/DL_ICP2/Documentation/Program_Code6.JPG)

Using the above code and variables loss and val_loss loss graph is plotted and the variables acc and val_acc, the accuracy plot is plotted.

**Reults:**

![](https://github.com/koushikkatakam1995/Python-DeepLearning_ICP/blob/master/DL_ICP2/Documentation/Program_Output1.JPG)

![](https://github.com/koushikkatakam1995/Python-DeepLearning_ICP/blob/master/DL_ICP2/Documentation/Program_Output2.JPG)

**Program 2:**

_plot one of the images in the test data, and then do inferencing to check what is the prediction of the fitted model on that single image in the test data._

**Python code:**

![](https://github.com/koushikkatakam1995/Python-DeepLearning_ICP/blob/master/DL_ICP2/Documentation/Program_Code7.JPG)

Using the predict_classes function, we have predicted the target label and in the following code I have shown the 30th test image.

**Results:**
![](https://github.com/koushikkatakam1995/Python-DeepLearning_ICP/blob/master/DL_ICP2/Documentation/Program_Output3.JPG)

**Program 3:**

_We had used 2 hidden layers and relu activation. Try to change the number of hidden layer and the activation to tanh or sigmoid and see what happens_

![](https://github.com/koushikkatakam1995/Python-DeepLearning_ICP/blob/master/DL_ICP2/Documentation/Program_Code3.JPG)

**Results:**
So, based on the results, the loss and accuracy before layer adding are Loss = 0.082, accuracy = 0.9808 and the loss and accuracy after layer adding are Loss = 0.085, accuracy = 0.9768. The performance is getting worse a little, in my opinion, more layer may overfitting the dataset and cause the loss increase and accuracy decrease.

![](https://github.com/koushikkatakam1995/Python-DeepLearning_ICP/blob/master/DL_ICP2/Documentation/Program_Output3.JPG)

**Bonus Question:**

_Run the same code without scaling the images, how the accuracy changes?_

![](https://github.com/koushikkatakam1995/Python-DeepLearning_ICP/blob/master/DL_ICP2/Documentation/Program_Output4.JPG)

Without scaling the accuracy still reduced.
