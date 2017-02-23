### Lab-5 Consist of three parts:-

 ## Part-1: Image Classification: in this part assignment I've created a dataset for Image Classification and the dataset consist of:

    "Airplanes"
    "Trains"
    "Motorbikes"

Let's see a sample of the dataset:

- Training dataset for "Airplanes":

![Airplanes Training dataset](https://camo.githubusercontent.com/5be4637f0e879b98793f1e20361c98eb131e38ee/68747470733a2f2f63646e2e706272642e636f2f696d616765732f79574f334c325a55372e706e67)

- Testing dataset for "Motorbikes":

![Testing dataset for "Motorbikes"](https://camo.githubusercontent.com/720d2030438e1be34827cd590af03bd7c82d94b4/68747470733a2f2f63646e2e706272642e636f2f696d616765732f79575252474f3251782e706e67)

Image classification is playing an important role in "Artificial intelligence" and many other fields, with it's important image classification can help in a numerous real-life applications. The dataset I have created is just a simple example to create model using Naive Bayes, where this model can identify the accuracy of an image with the given label. This model will help in identifying between different transportation modes "airplanes","trains","motorbikes" as it sound simple we can apply our problem to a various real-life applications. 

* Now Let's see how "Naive Bayes" is doing with our image classification problem.

    - Predicting Motorbike as Airplane

![](https://cdn.pbrd.co/images/BvNa2KLnV.png)

    - Predicting Train as Airplane

![](https://cdn.pbrd.co/images/BvOKINAnd.png)

    - Accuracy and Confusion Matrix:

![](https://cdn.pbrd.co/images/BvQyASYlk.png)

`It's clear that Naive Bayes performed -less- than Decision trees from Previous lab.`

***
###      - Part-2 Creating Client application using Spark API.
***
For the same problem and dataset I have, I'm using what I've learned from Lab-5 tutorial to let Client use the test images and a web-page application.

- `'Index page where client can see all images.'`

![](https://github.com/AhmedAlbishri/CS5542-_LabAssignmets/blob/master/Lab%20Assignment%205/Client%20app%20-%20Spark%20API/Documentaion/SparkWebAPI-2A.PNG?raw=true)

- `'First Prediction motorbike as motorbike'`

![](https://github.com/AhmedAlbishri/CS5542-_LabAssignmets/blob/master/Lab%20Assignment%205/Client%20app%20-%20Spark%20API/Documentaion/SparkWebAPI-1A.PNG?raw=true)

- `'Second Prediction train as train'`

![](https://github.com/AhmedAlbishri/CS5542-_LabAssignmets/blob/master/Lab%20Assignment%205/Client%20app%20-%20Spark%20API/Documentaion/SparkWebAPI-3A.PNG?raw=true)

- `'Third Prediction airplane as airplane'`

![](https://github.com/AhmedAlbishri/CS5542-_LabAssignmets/blob/master/Lab%20Assignment%205/Client%20app%20-%20Spark%20API/Documentaion/SparkWebAPI-4A.PNG?raw=true)

- `'Fourth Prediction airplane as motorbike'`

![](https://github.com/AhmedAlbishri/CS5542-_LabAssignmets/blob/master/Lab%20Assignment%205/Client%20app%20-%20Spark%20API/Documentaion/SparkWebAPI-5A.PNG?raw=true)

***
###      - Part-3 Creating Google Conversation API app for video summary.
***

For this app I've created all the required accounts in api.ai & heroku.com. After deploying the webhook with heroku and creating Intents and Entities at api.ai the app is able to respond with the video summary.

- `Creating a heroku app and deploying the webhook`


![](https://cdn.pbrd.co/images/BGvmJFQnS.png)

- ` JSON response from webhook`

![](https://cdn.pbrd.co/images/BGvxUmDrO.png)

- `Web Simulator`

![](https://cdn.pbrd.co/images/BGweSWUU2.png)

- `api.ai test`

![](https://cdn.pbrd.co/images/BGwqtRGAs.png)