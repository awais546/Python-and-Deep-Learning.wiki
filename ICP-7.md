# **Python and Deep Learning**

## **Introduction**

In this lab we learned about one of the most important module of AI known as natural language processing. We learned the basic topics of natural language processing like tokenization, stemming, lemmatization etc. The library used for natural language processing in python is NLTK. 

## **Tasks**

The tasks performed in this lab are as follows.
* Perform tokenization and apply SVM
* Extract the text from the URL and save it in the text file
* Perform NLTK processes on the text

### **Tokenization and SVM** 

The dataset used for this is **fetch_20newsgroups**. In order to import the SVM model you can apply the following code.
_**from sklearn.svm import SVC**_

By comparing the SVM model with naive bayes model we see that SVM performed better. The accuracy is shown in the following screenshot.

![](https://user-images.githubusercontent.com/44099157/95641635-23005400-0a69-11eb-9002-4b92b5905f6d.JPG)

By changing the tdif vectorizer to bigram the accuracy of both the models have decreased as shown in the following screenshot.

![](https://user-images.githubusercontent.com/44099157/95641637-23005400-0a69-11eb-8cab-13bff6f1e34d.JPG)

By adding the stop words argument as English we can see the the accuracy has increased more.

![](https://user-images.githubusercontent.com/44099157/95641636-23005400-0a69-11eb-9a33-53b253a8c803.JPG)

### **Extract text from URL**

The texts from the url can be extracted using the Beautifulsoup4 library. The following code shows the method to extract and save it in the text file.

![](https://user-images.githubusercontent.com/44099157/95641622-209dfa00-0a69-11eb-930f-25b61155c640.JPG)

### **NLTK Operations**

**Tokenization**

Tokenization can be performed using the following code.

![](https://user-images.githubusercontent.com/44099157/95641638-2398ea80-0a69-11eb-8164-974ada720f1b.JPG)

![](https://user-images.githubusercontent.com/44099157/95641634-2267bd80-0a69-11eb-86d8-977d18572d8b.JPG)

![](https://user-images.githubusercontent.com/44099157/95641641-2398ea80-0a69-11eb-889f-f817f6e8717c.JPG)

**POS Tagging**

To perform POS tagging use the following code.

![](https://user-images.githubusercontent.com/44099157/95641627-21cf2700-0a69-11eb-848c-d70180895fc2.JPG)

![](https://user-images.githubusercontent.com/44099157/95641629-21cf2700-0a69-11eb-8ea5-83f460f7b2da.JPG)

**Stemming**

Three types of stemming is performed. The code is shown below.

![](https://user-images.githubusercontent.com/44099157/95641632-2267bd80-0a69-11eb-83bf-56e94d8e2809.JPG)

![](https://user-images.githubusercontent.com/44099157/95641633-2267bd80-0a69-11eb-8bbc-0f4c73ce2a48.JPG)

**Lemmatization**

Lemmatization can be performed using the following code.

![](https://user-images.githubusercontent.com/44099157/95641623-21369080-0a69-11eb-87ef-cc13660d4287.JPG)

![](https://user-images.githubusercontent.com/44099157/95641624-21369080-0a69-11eb-8dec-f86035132772.JPG)

**Trigram**

Trigram can be made using the following code. Trigram is applied on each sentence generated from the sentence tokenization.

![](https://user-images.githubusercontent.com/44099157/95641639-2398ea80-0a69-11eb-8d69-98444df79042.JPG)

![](https://user-images.githubusercontent.com/44099157/95641640-2398ea80-0a69-11eb-96a5-1a0f8f18135f.JPG)

**Named Entity Recognition**

Use the following code for NER applied on each line of text.

![](https://user-images.githubusercontent.com/44099157/95641625-21369080-0a69-11eb-9453-db98c3aa794e.JPG)

![](https://user-images.githubusercontent.com/44099157/95641626-21369080-0a69-11eb-9ecd-7455b0d81113.JPG)