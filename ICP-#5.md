**Submitted by:**

Koushik Katakam – 11


**Goals:**

_The goals of the ICP 5:_

Regression techniques
1. Linear Regression
2. Multiple Regression


**Technologies Used:**

* Pycharm

**Program 1**

_Delete all the outlier data for the GarageArea field (for the same data set in the use case: House Prices)_

**Results:**
![](https://github.com/koushikkatakam1995/Python-DeepLearning_ICP/blob/master/ICP5/Documentation/Program1_Code1.JPG)

The above part of code displays a scatter plot for the GarageArea field and the SalesPrice column. The resulted plot is as follows.

![](https://github.com/koushikkatakam1995/Python-DeepLearning_ICP/blob/master/ICP5/Documentation/Program1_Output1.JPG) 

From the plot it is clear that the plot has anamoly data after 1000 and below 200. So, these data has to be eliminated and then plotted. The code is as shown below.

![](https://github.com/koushikkatakam1995/Python-DeepLearning_ICP/blob/master/ICP5/Documentation/Program1_Code2.JPG)

The part of the code train.GarageArea < 200 and train.GarageArea >1000 chooses those data and filters them. And the result is as follows.

![](https://github.com/koushikkatakam1995/Python-DeepLearning_ICP/blob/master/ICP5/Documentation/Program1_Output2.JPG)

**Program 2**

**Create Multiple Regression for the “wine quality” dataset. In this data set “quality” is the target label.Evaluate the model using RMSE and R2 score.**

**Choose the dataset available in the [Link](https://umkc.box.com/s/ohp4ys6b1gv1qa8wxh7infnzw13vjeso)**. 

_Part-1_

_You need to find the top 3 most correlated features to the target label(quality)._

![](https://github.com/koushikkatakam1995/Python-DeepLearning_ICP/blob/master/ICP5/Documentation/Program2_Code1.JPG)

This part of code deals
 with the numeric data and the .corr() function correlates the data with the target variable. And it prints the top 3 variables.

![](https://github.com/koushikkatakam1995/Python-DeepLearning_ICP/blob/master/ICP5/Documentation/Program2_Code2.JPG)

This part of code displays the null values present in the dataset. It counts the entire null values and results the null count. This results in the following output:

![](https://github.com/koushikkatakam1995/Python-DeepLearning_ICP/blob/master/ICP5/Documentation/Program2_Output1.JPG)

**You need to delete the null values in the data set**

If any null values are found, the following code deletes the following data.
![](https://github.com/koushikkatakam1995/Python-DeepLearning_ICP/blob/master/ICP5/Documentation/Program2_Code3.JPG)

Now after handling the null values, fitting the regression model,using the following code.
![](https://github.com/koushikkatakam1995/Python-DeepLearning_ICP/blob/master/ICP5/Documentation/Program2_Code4.JPG)

It uses the test_train_split function for splitting the data and then fitting the model.

The scores are calculated using the following code.
![](https://github.com/koushikkatakam1995/Python-DeepLearning_ICP/blob/master/ICP5/Documentation/Program2_Code5.JPG)

It results in the two scores namely RMSE called Root mean square Error, and R2 error. 

**Important**

The value of RMSE should be as minimal as possible and the value of R2 should be near to 1. The scores of the dataset given are as follows.

![](https://github.com/koushikkatakam1995/Python-DeepLearning_ICP/blob/master/ICP5/Documentation/Program2_Output2.JPG)