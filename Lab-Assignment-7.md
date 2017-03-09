Lab assignment-7

In this lab it's required to implement a linear regression model for a dataset using Tensorflow.

The used dataset is about housing values in suburbs of Boston.

The dataset been loaded with "sklearn" library as "boston" dataset, the dataset contains:

* sample total 506.
* Dimensionality 13.
* Features real, positive.
* Targets real 5. -50.

The dataset is devied into two-parts as:

Training(0.80) & Testing(0.20)

By training the model on training data we can use the linear regression for the testing part. 

`y_ = tf.matmul(X, W)
cost = tf.reduce_mean(tf.square(y_ - Y))
training_step = tf.train.GradientDescentOptimizer(learning_rate).minimize(cost)`

Below pictures show result for running this model on the dataset:

- Training cost plot:

![](https://github.com/AhmedAlbishri/CS5542-_LabAssignmets/blob/master/Lab%20Assignment%207/Documentation/Training%20Cost%20Plot.PNG?raw=true)

- Linear Regression Plot:

![](https://github.com/AhmedAlbishri/CS5542-_LabAssignmets/blob/master/Lab%20Assignment%207/Documentation/Linear%20regression%20plot.PNG?raw=true)

- Console results:

![](https://github.com/AhmedAlbishri/CS5542-_LabAssignmets/blob/master/Lab%20Assignment%207/Documentation/Console%20results.PNG?raw=true)