# **Python and Deep Learning**
## **Introduction**
In this ICP we studied another module of **Machine Learning** which is **Linear Regression**. We studied different types of Linear Regression. One is the Simple Linear Regression and the other is Multi Regression. 
In simple linear regression there is only one feature whereas in multi regression there are more than one features.

## **Tasks**

The tasks are as follows.
* Delete outliers for the GarageArea column.
* Implement Linear Regression on the wine quality dataset and evaluation of the model.

### **Taks-1**

In this task we first evaluated the outliers which can be seen using the scatter plot. 

![](https://user-images.githubusercontent.com/44099157/94329578-cfc6d580-ff81-11ea-9215-4c49e0f21aa6.JPG)

There are different ways to remove the outliers. For this data set I have used the method of Inner Quartile Range (IQR) method. The image below shows the scatter plot after the removal of outliers.

![](https://user-images.githubusercontent.com/44099157/94329581-cfc6d580-ff81-11ea-8618-2efd62455814.png)

### **Task-2**

In this task we had to perform linear regression on the wine quality data set. In order to get the correlation I applied the function of generating heat map in order to visualize the correlation matrix. 

![](https://user-images.githubusercontent.com/44099157/94329583-d05f6c00-ff81-11ea-9ae3-65048081bf47.png)

Removal of null values can be shown in the following screenshot.

![](https://user-images.githubusercontent.com/44099157/94329579-cfc6d580-ff81-11ea-81ea-8491e45bc24e.JPG)

The top 3 correlation features are

![](https://user-images.githubusercontent.com/44099157/94329582-d05f6c00-ff81-11ea-8167-741e42c6490e.JPG)

Bottom 3 correlation features are

![](https://user-images.githubusercontent.com/44099157/94329574-ce95a880-ff81-11ea-9d9b-ea2e3913fc04.JPG)

The final result of regression after training the models is given below.

![](https://user-images.githubusercontent.com/44099157/94329577-cfc6d580-ff81-11ea-80cd-cadcaea571d8.png)

Evaluation using RMSE and R2 score is shown below.

![](https://user-images.githubusercontent.com/44099157/94329576-cf2e3f00-ff81-11ea-97be-b8b7ea55e86d.JPG)