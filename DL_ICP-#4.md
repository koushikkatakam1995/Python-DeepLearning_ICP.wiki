**Submitted by:**

Koushik Katakam – 11


**Goals:**

_The goals of the DL-ICP 1:_

ImageClassification with CNN

1. Training the model

2. Evaluating the model

**Technologies Used:**

* Pycharm

**Program 1:**

_Follow the instruction below and then report how the performance changed.(apply all at once)._

_* Convolutional input layer, 32 feature maps with a size of 3×3 and a rectifier activation function._
_* Dropout layer at 20%._
_* Convolutional layer, 32 feature maps with a size of 3×3 and a rectifier activation function._
_* Max Pool layer with size 2×2._
_* Convolutional layer, 64 feature maps with a size of 3×3 and a rectifier activation function._
_* Dropout layer at 20%......_

Did the performance change?

![](https://github.com/koushikkatakam1995/Python-DeepLearning_ICP/blob/master/DL_ICP4/Documentation/Program_Output4.JPG)

Initially, I have used the given source code with 5 epochs and got the accuracy of about 60% for the given dataset.

![](https://github.com/koushikkatakam1995/Python-DeepLearning_ICP/blob/master/DL_ICP4/Documentation/Program_Code1.JPG)

The accuracy after adding the layers.

![](https://github.com/koushikkatakam1995/Python-DeepLearning_ICP/blob/master/DL_ICP4/Documentation/Program_Output3.JPG)

After adding the required layers given in the ICP, the accuracy have reduced to 49%. It is obvious that adding an extra layers with different feature maps, the complexity of the model increases reducing the accuracy.

**Program 2:**

_Visualize the graphand losswith TensorBoard_

![](https://github.com/koushikkatakam1995/Python-DeepLearning_ICP/blob/master/DL_ICP4/Documentation/Program_Code2.JPG) 

The results in the tensorboard are as follows:

Loss and Accuracy plot

![](https://github.com/koushikkatakam1995/Python-DeepLearning_ICP/blob/master/DL_ICP4/Documentation/Program_Output1.JPG)

Val_acc and val_loss plot

![](https://github.com/koushikkatakam1995/Python-DeepLearning_ICP/blob/master/DL_ICP4/Documentation/Program_Output2.JPG)

**program 3:**

_predict the first 4 image of the test data. Then, print the actual label for those 4 images (label means the probability associated with them) to check if the model predicted correctly or not._

![](https://github.com/koushikkatakam1995/Python-DeepLearning_ICP/blob/master/DL_ICP4/Documentation/Program_Code3.JPG)

Results:

![](https://github.com/koushikkatakam1995/Python-DeepLearning_ICP/blob/master/DL_ICP4/Documentation/Program_Output3.JPG)

The above vector shows the predicted values and the next vector shows the original values.