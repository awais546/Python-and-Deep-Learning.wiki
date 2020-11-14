# **Python and Deep Learning**

## **Introduction**

In this lab we covered the deep learning through convolutional neural network. Convolutional neural networks are mainly used for image classification. For this lab we trained the model on CIFAR-10 dataset. 

## **Tasks**

The tasks are as follows.

* Modify the model
* Predict the 4 classes and show it on plot
* Visualize loss and accuracy using history object
* Save the model and then predict the images used loaded model

### **Modify the model**

The model is modified by adding multiple convolutional layers, drop outs, max pooling layer and fully connected layer. The summary of the model is given below.

![](https://user-images.githubusercontent.com/44099157/99140032-9f0b3000-2603-11eb-966b-8227a0cd5b6b.JPG)

The accuracy of the model before modifying the model is given below.

![](https://user-images.githubusercontent.com/44099157/99140030-9e729980-2603-11eb-900e-dac1b838f86d.JPG)

After the modification the accuracy of the model increased. It is shown below.

![](https://user-images.githubusercontent.com/44099157/99140026-9dda0300-2603-11eb-9a8b-d513f9fdb7a6.JPG)

### **Prediction of 4 classes**

The model predicted the classes as shown below.

![](https://user-images.githubusercontent.com/44099157/99140029-9e729980-2603-11eb-845d-118ac73f9f50.JPG)

### **Visualize loss and accuracy**

The loss and accuracy of the of the model is shown below.

![](https://user-images.githubusercontent.com/44099157/99140027-9e729980-2603-11eb-882a-7cb5373c958a.JPG)

### **Save and load model**

Save the model using the following code

![](https://user-images.githubusercontent.com/44099157/99140034-9f0b3000-2603-11eb-98c8-5fb1ebfd7c1c.JPG)

Load the model using the following screenshot

![](https://user-images.githubusercontent.com/44099157/99140031-9e729980-2603-11eb-8ca3-d5d8076c1d71.JPG)

The following output was generated using the new model loaded.

![](https://user-images.githubusercontent.com/44099157/99140033-9f0b3000-2603-11eb-9bd1-d7501e847366.JPG)