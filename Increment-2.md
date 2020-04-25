### Python for Deep. Learning Project Increment-2

# Traffic Signs Recognition

***


**Team 7 contribution:**

_Avinash Ganguri (ID – 6), Model Evaluation with different hyperparameters_

_Sri Sai Nikhil Kantipudi (ID – 10), Model Analysis with callback functions and accuracy_

_Dileep Reddy Peddakam (ID – 19), Plotting and creating GUI in Tkinter_


**Done so far:**

**Increment -1**

1.	Preprocessed the Data,

-	Resizing the images
-	Scaling the data
-	One hot encoding using to_categorial

2.	Building our CNN Model using keras.

3.	Plotted the loss and accuracy using history object.

4.	Displayed a sample image from the test data set

5.	Predicting the accuracy of our model with test labels data file

**Increment -2**

6.	Modifying our CNN Model with different hyperparameters to improve the accuracy.

7.	Implemented callback functions such as Early stopping in our model

8.	Created a Desktop Application using Tkinter python library to upload the image and classify it.

**Remaining Parts to be Done for Final Increment:**

-	Make sure to classify the images on real world images too, other than from the test data set.

-	Creating a Web application using flask and will classify the images. If possible, will try to host the site so that it can be accessible to the public.

**Challenges faced:**

-	Running the environment in local machine is quite hard with package dependency issues.
-	Even with Google Co-Lab’s gpu and tpu, to train the large dataset is tedious and time taking as it requires the Colab pro, so we preferred running it on Jupyter Notebook instead.
-	Running more epochs again and again when changing the model features is such a drag.

**Screenshots:**

Importing the Libraries,

![](https://github.com/avinashganguri/Traffic-Signs-Recognition/blob/master/pics/1.png) 

Loading the data and resizing it,

 ![](https://github.com/avinashganguri/Traffic-Signs-Recognition/blob/master/pics/2.png)

  ![](https://github.com/avinashganguri/Traffic-Signs-Recognition/blob/master/pics/3.png)


Preprocessing the data,

-	Splitting and scaling the data
-	One hot encoding

![](https://github.com/avinashganguri/Traffic-Signs-Recognition/blob/master/pics/4.png)
 
Building the CNN Model and Compiling it,

For Increment 1:

 
![](https://github.com/avinashganguri/Traffic-Signs-Recognition/blob/master/pics/5.png)

Training the model with 10 epochs,

![](https://github.com/avinashganguri/Traffic-Signs-Recognition/blob/master/pics/6.png) 


For Increment 2:

Modified the CNN Model with different Hyperparameters,

Model 1
 
![](https://github.com/avinashganguri/Traffic-Signs-Recognition/blob/master/pics2/1.png)

Training Model 1
 
![](https://github.com/avinashganguri/Traffic-Signs-Recognition/blob/master/pics2/2.png)

The Accuracy is 86.5% and the Validation Accuracy is 97.7% for Model 1.


Model 2
 
![](https://github.com/avinashganguri/Traffic-Signs-Recognition/blob/master/pics2/3.png)

Training Model 2
 
![](https://github.com/avinashganguri/Traffic-Signs-Recognition/blob/master/pics2/4.png)

The Accuracy is 96.1% and the Validation Accuracy is 99.5% for Model 2.

Model 3

![](https://github.com/avinashganguri/Traffic-Signs-Recognition/blob/master/pics2/5.png)

Training Model 3

![](https://github.com/avinashganguri/Traffic-Signs-Recognition/blob/master/pics2/6.png)
 

The Accuracy is 97.9% and the Validation Accuracy is 99.4% for Model 2.




Model 4

![](https://github.com/avinashganguri/Traffic-Signs-Recognition/blob/master/pics2/7.png)
 

Training Model 4

-	With Early Stopping as Callback Function

 ![](https://github.com/avinashganguri/Traffic-Signs-Recognition/blob/master/pics2/8.png)


When the model is trained with 20 Epochs, it is observed that Epoch 16 is the best Epoch and it stopped further and saved it the best accuracy to get.

![](https://github.com/avinashganguri/Traffic-Signs-Recognition/blob/master/pics2/9.png)
 

The Accuracy is 98.5% and the Validation Accuracy is 99.7% for Model 4.

After trying out different Hyperparameters and changing several combinations of layers and activation functions with different optimizers, we preferred Model 4 as our best fit.
Plotting the Loss and Accuracy using the History Object,

 

 

Displaying a Test Image,

![](https://github.com/avinashganguri/Traffic-Signs-Recognition/blob/master/pics/7.png) 


Predicting the model with Test data file and displaying the accuracy of the model,

 ![](https://github.com/avinashganguri/Traffic-Signs-Recognition/blob/master/pics2/10.png)

The Accuracy with the test data is 97.4%


Creating GUI (Desktop Application)

-	Using Tkinter Python Library 
-	Loading the ‘model.h5’ binary file to the Python script to classify

 
 ![](https://github.com/avinashganguri/Traffic-Signs-Recognition/blob/master/pics2/11.png)


 ![](https://github.com/avinashganguri/Traffic-Signs-Recognition/blob/master/pics2/12.png)

 ![](https://github.com/avinashganguri/Traffic-Signs-Recognition/blob/master/pics2/13.png)


 ![](https://github.com/avinashganguri/Traffic-Signs-Recognition/blob/master/pics2/14.png)

![](https://github.com/avinashganguri/Traffic-Signs-Recognition/blob/master/pics2/15.png)

