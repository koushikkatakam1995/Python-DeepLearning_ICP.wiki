**Submitted by:**

Koushik Katakam – 11


**Goals:**

_The goals of the ICP 6:_

* KMeans Clustering

**Technologies Used:**

* Pycharm

**Program 1**

**Apply K means clustering for the dataset provided in [Link](https://umkc.box.com/s/a9lzu9qoqfkbhjwk5nz9m6dyybhl1wqy).**

![](https://github.com/koushikkatakam1995/Python-DeepLearning_ICP/blob/master/ICP6/Documentation/Program1_Code1.JPG)

The above code reads the dataset using pandas library and then just counting the values of the tenure column present in the dataset. The code also finds the nulls present in the dataset and prints the count of the null data present in the dataset.
The result is as follows.
![](https://github.com/koushikkatakam1995/Python-DeepLearning_ICP/blob/master/ICP6/Documentation/Program1_Output1.JPG)

From the code it is obvious that Minimum_payments and credit_limit has null values. 

**Remove any null values by the mean.**
![](https://github.com/koushikkatakam1995/Python-DeepLearning_ICP/blob/master/ICP6/Documentation/Program1_Code2.JPG)
The values of the nulls are replaced by the mean using the .mean() function.

**Use the elbow method to find a good number of clusters with the KMeans algorithm**

The Elbow method is used for calculating the optimal number of clusters with KMeams Algorithm, it takes a list and then in the range of clusters from 1 to 7 (it can be any number) apply KMeans for every iteration like applying Kmeans for K = 1 cluster, K = 2 clusters and so on. When applied the KMeans to all the clusters the mean is appended to the list.
Form the obtained mean a optimal cluster is found and plotted.

![](https://github.com/koushikkatakam1995/Python-DeepLearning_ICP/blob/master/ICP6/Documentation/Program1_Code3.JPG)

The plot is as follows:

![](https://github.com/koushikkatakam1995/Python-DeepLearning_ICP/blob/master/ICP6/Documentation/Program1_Output2.JPG)

The plot shows that optimum comes for k = 3 clusters. 

Now, applying KMeans by taking K = 3 by using the following code and the score is also calculated.

![](https://github.com/koushikkatakam1995/Python-DeepLearning_ICP/blob/master/ICP6/Documentation/Program1_Code4.JPG)

And the results are:

![](https://github.com/koushikkatakam1995/Python-DeepLearning_ICP/blob/master/ICP6/Documentation/Program1_Output3.JPG)

**Standardization**

![](https://github.com/koushikkatakam1995/Python-DeepLearning_ICP/blob/master/ICP6/Documentation/Program1_Code5.JPG)

The reason for applying standardization is because if the columns in the dataset are having two differnt ratios of values say for example if height column has 160,170 and so on and weight column has 70,80 and so on. The Kmeans generally deals with the numerical data and as the values have higher priority, so standardization technique assigns equal priority to the variables.

**Apply PCA on the same dataset**

![](https://github.com/koushikkatakam1995/Python-DeepLearning_ICP/blob/master/ICP6/Documentation/Program1_Code6.JPG)

After standardization of the data, apply PCA on the standarized data, which reduces the 18 dimensions to 2 dimensions.The result is as follows:

![](https://github.com/koushikkatakam1995/Python-DeepLearning_ICP/blob/master/ICP6/Documentation/Program1_Output4.JPG)

**Bonuspoints**

**Apply kmeans algorithm on the PCA result and report your observation if the score improved or not?**

![](https://github.com/koushikkatakam1995/Python-DeepLearning_ICP/blob/master/ICP6/Documentation/Program1_Code7.JPG)

The Kmeans algorithm is applied to PCA data, so that the result obtained is:

![](https://github.com/koushikkatakam1995/Python-DeepLearning_ICP/blob/master/ICP6/Documentation/Program1_Output5.JPG)

This results in decrease after PCA because we have performed standardization which is not useful for this particular dataset.