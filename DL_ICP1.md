#                                                Python - DL_ICP1
Name: Roshna Toke

Class ID - 50

## 1. Added more Dense layers to the existing code and checked how the accuracy changes.

  a. We have imported the required libraries.

  b. Load given diabete.csv file.

  c. Divide the train, test data in respective variables.

![1](https://github.com/roshna1924/Python/blob/master/DL_ICP1/Documents/1.jpg)

  d. Created a sequential model.

  e. In hyperparameter, added a hidden layer with **(neurons = 20)** with activation='relu', and activation='sigmoid' for the output layer.

  f. Checked the accuracy score in its summary report, which is **72%.**

![2](https://github.com/roshna1924/Python/blob/master/DL_ICP1/Documents/2.jpg)

  g. After that, we have added a different hidden layer **(neurons = 80)** in the same and checked the accuracy.

  f. Accuracy = **73%**

![3](https://github.com/roshna1924/Python/blob/master/DL_ICP1/Documents/3.jpg)


## 2. Change the data source to the Breast Cancer dataset * available in the source folder and make the required changes.

  a. In a given data set, the target variable is **'Diagnosis'**.

  b. Therefore, y is for diagnosis.

  c. We are printing the count of respective categories **(M/B)** of tumors.

  d. We are using LabelEncoder to encode the NaN labels into numbers. **(M=1,B=0)**

![4](https://github.com/roshna1924/Python/blob/master/DL_ICP1/Documents/4.jpg)

![5](https://github.com/roshna1924/Python/blob/master/DL_ICP1/Documents/5.jpg)

  e. We created a sequential model and checked its accuracy in summary.

  f. Accuracy = **94%**

![6](https://github.com/roshna1924/Python/blob/master/DL_ICP1/Documents/6.jpg)


## 3. Normalize the data before feeding the data to the model and check how the normalization change your accuracy 

  a. Here we are using the same Data set.

  b. Using given code : 
     
     from sklearn.preprocessing import StandardScaler

     sc = StandardScaler()

  c. And calculating its accuracy in its summary.
 
     Accuracy = **82%**

  d. After Normalization, we can say that its accuracy score has been decreased.

![7](https://github.com/roshna1924/Python/blob/master/DL_ICP1/Documents/7.jpg)

