Python for Deep. Learning Project Increment-1

Traffic Signs Recognition


Team 7 contribution:

Avinash Ganguri (Class ID – 6), CNN Model Analysis and Evaluation
Sri Sai Nikhil Kantipudi (Class ID – 10), Plotting and testing the model accuracy
Dileep Reddy Peddakam (Class ID – 19), Preprocessing the Data in different formats

Done so far:

1.	Preprocessed the Data,

-	Resizing the images
-	Scaling the data
-	One hot encoding using to_categorial

2.	Building our CNN Model using keras.

3.	Plotted the loss and accuracy using history object.

4.	Displayed a sample image from the test data set

5.	Predicting the accuracy of our model with test labels data file

Remaining Parts to be Done:

a.	Improve the accuracy of our model.

b.	Create a Desktop Application, a User interface to upload the image and get the meaningful result.





Challenges faced:

-	Running the environment in local machine is quite hard with package dependency issues.
-	Even with Google Co-Lab’s gpu and tpu, to train the large dataset is tedious and time taking as it requires the Colab pro, so we preferred running it on Jupyter Notebook instead.
-	Running more epochs again and again when changing the model features is such a drag.

Screenshots:

Importing the Libraries,

 

Loading the data and resizing it,

 

 

Preprocessing the data,

-	Splitting and scaling the data
-	One hot encoding
 
Building the CNN Model and Compiling it,

 


Training the model with 10 epochs,

 
Plotting the Loss and Accuracy using the History Object,

 

 
Displaying a Test Image,

 


Predicting the model with Test data file and displaying the accuracy of the model,

 
