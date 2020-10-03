# **Python and Deep Learning**

## **Introduction**

In this ICP we studied another type of machine learning called the clustering. We focused on the specific type of clustering which is the K-Mean Clustering. Also we studied how can we measure the performance of K-Means and increase the performance of it. 

## **Tasks**

The tasks are as follows.
* Apply K-Means clustering to the data. (https://umkc.box.com/s/a9lzu9qoqfkbhjwk5nz9m6dyybhl1wqy)
* Remove null values with the mean
* Use the elbow method to find a good number of clusters with the KMeans algorithm
* Calculate the silhouette score for the above clustering
* Try feature scaling to see if it will improve the Silhouette score
* Apply PCA on the same dataset

### ### **Apply K-Means**

In order to apply K-Means clustering on the dataset there is some pre-processing required. Firstly a column with the name CUST_ID is removed. After that the null values are replaced with the mean of each column. After that the features and result dataframe are made.

![](https://user-images.githubusercontent.com/44099157/94980837-fc836b80-04f2-11eb-9db7-d532070350db.JPG)

Once the data is pre-processed we have to determine the constant for number of cluster. The best way to find it out is by elbow method. The graph shown below shows that the best value for neighboring values is 3. 

![](https://user-images.githubusercontent.com/44099157/94980834-fbead500-04f2-11eb-9042-522ec46dc863.png)

Using 3 as the cluster value we can determine the Silhouette value. The closer it is to 0 the more accurate it is. 

![](https://user-images.githubusercontent.com/44099157/94980840-fc836b80-04f2-11eb-96e0-a675aa23baf8.JPG)

### **Feature scaling**

Feature scaling is applied using the PCA and standardization. Following is the screenshot showing the code to scale the data. The dataframe after PCA scaling to 2 columns is renamed having first column as Feature1 and second column as Feature with the final column as TENURE.

![](https://user-images.githubusercontent.com/44099157/94980839-fc836b80-04f2-11eb-91b7-ca72e1b95688.JPG)

The dataframe made is shown below.

![](https://user-images.githubusercontent.com/44099157/94980836-fbead500-04f2-11eb-9ee7-a81908fcf3f8.JPG)

### **Bonus Question**

After applying the PCA we have two features. We can apply K-Means using this new dataframe. After applying the elbow method the new cluster neighbor constant is for which is shown below.

![](https://user-images.githubusercontent.com/44099157/94980835-fbead500-04f2-11eb-8d7d-d5d9d7f59e37.png)

We can see that the new constant is now 4. Using this constant the Shilhouette score has improved.

![](https://user-images.githubusercontent.com/44099157/94980911-88959300-04f3-11eb-8918-aa49eacb4bf0.JPG)

We can visualize the clustering as follows.

![](https://user-images.githubusercontent.com/44099157/94980833-fb523e80-04f2-11eb-95fb-b0177c9548fb.JPG)

