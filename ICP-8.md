# **Introduction to Python and Deep Learning**

## **Introduction**

In this lab we learned the basics of deep learning and its basic modules. In order to perform deep learning we are using the library Keras and Tensorflow.

## **Tasks**

The tasks to perform in this lab are as follows.
* Add a dense layer to already made model
* Change the dataset to breast cancer dataset
* Transform the data using the StandarScaler library

### **Dense Layer**

Currently the model was working on only two layers. First was the input layer having 8 inputs features and 20 neurons. The **loss** and **accuracy** without adding a new layer is shown below.

![](https://user-images.githubusercontent.com/44099157/96327428-19de2c80-0fff-11eb-91f3-881a352081e1.JPG)

A new layer is added in between the input layer and the output layer having 8 neurons. To add the dense layer the following code is used.

![](https://user-images.githubusercontent.com/44099157/96327431-1a76c300-0fff-11eb-809c-6a1f34fbb3f5.JPG)

After adding the screenshot the loss has been **decreased** and the accuracy has been **increased** as shown in the following screenshot.

![](https://user-images.githubusercontent.com/44099157/96327433-1b0f5980-0fff-11eb-8a06-57c7879ebfdc.JPG)

### **Breast Cancer Dataset**

Now a new dataset is introduced to the model. The dataset has different features. First the target column of **Malignant** and **Benign** is changed to **1** and **0** respectively. After running the model on this dataset the loss and accuracy is shown below.

![](https://user-images.githubusercontent.com/44099157/96327430-1a76c300-0fff-11eb-9309-0ba436771e06.JPG)

We can increase the accuracy and decrease the loss of the model by normalizing the dataset using StandardScaler library. Use the following code on the input features to transform it.

![](https://user-images.githubusercontent.com/44099157/96327432-1b0f5980-0fff-11eb-834e-6921c26a208b.JPG)

After normalizing the result the loss has been decreased and accuracy has been increased.

![](https://user-images.githubusercontent.com/44099157/96327429-1a76c300-0fff-11eb-9295-92a1b3a0146a.JPG)

