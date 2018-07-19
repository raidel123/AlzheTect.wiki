# Machine Learning Classifiers

Classifier file location: [mlearning.py](https://github.com/raidel123/AlzheTect/blob/master/trunk/src/utils/mlearning.py)

## Classifiers Used
* _**K-Nearest Neighbors (KNN)**_ : Using 5 neighbors to classify
* _**Support Vector Machine (SVM)**_
* _**K-Means**_
* _**Deep Neural Network (DNN)**_ : Using 11 layers in total (1 input + 9 hidden +  1 output)

## Using the Classifiers For Training And Testing

The classifier functions will perform the following high-level operations to the data before training/fitting the models or predicting:
* _**Get relevant features**_ - based on the selected_features table of the database. Determined to be the best indicators for each classification using a random forest regressor, as well as some other fields for testing results.
*  _**Transform the data**_ - Get a pandas dataframe object of the relevant features determined, and drop the unnecessary features not used by the classifier.
* _**Convert data object to numerical values**_
* _**Handling missing features**_ - An imputer is used to replace all the values that are missing or NaN by replacing the missing field with the mean value along the axis.
* _**Scaling the data**_ - The data is standardized through mean removal and variance scaling using scikit-learn pre-processing scaler.


### K-Nearest Neighbors (KNN)

#### Training
`knn_train(src, model_loc)`

Parameter(s):
* _src_ : input csv file or string that contains the information to train the knn classifier.
* _model_loc_ : filename (with/without) path of the location to save the trained model

Return: None

Notes: This function will train a k-nearest neighbor classifier, using k=5. It will train a model based on the source _src_ file passed in as parameter and save the trained model to the specified _model_loc_ parameter.

#### Predicting
`knn_predict(model_loc, input_data)`

Parameter(s):
* _model_loc_ : filename (with/without) path of the location of the trained model
* _input_data_ : name of csv file of string containing csv data to predict on

Return: A dictionary containing the following fields for each of the predicted data sets:
* RID of patient predicted on
* Original diagnosis (DXCHANGE) of patient
* Predicted diagnosis (DXCHANGE) of patient
* Probability of the predicted diagnosis

Notes: This function will load the pre-trained model passed as parameter and predict on new data sets using the pre-trained model.

### Support Vector Machines (SVM)

#### Training
`svm_train(src, model_loc)`

Parameter(s):
* _src_ : input csv file or string that contains the information to train the classifier.
* _model_loc_ : filename (with/without) path of the location to save the trained model

Return: None

Notes: This function will train an svm classifier. It will train a model based on the source _src_ file passed in as parameter and save the trained model to the specified _model_loc_ parameter.


#### Predicting
`svm_predict(model_loc, input_data)`

Parameter(s):
* _model_loc_ : filename (with/without) path of the location of the trained model
* _input_data_ : name of csv file of string containing csv data to predict on

Return: A dictionary containing the following fields for each of the predicted data sets:
* RID of patient predicted on
* Original diagnosis (DXCHANGE) of patient
* Predicted diagnosis (DXCHANGE) of patient
* Probability of the predicted diagnosis

Notes: This function will load the pre-trained model passed as parameter and predict on new data sets using the pre-trained model.

### K-Means

#### Training
`kmeans_train(src, model_loc)`

Parameter(s):
* _src_ : input csv file or string that contains the information to train the classifier.
* _model_loc_ : filename (with/without) path of the location to save the trained model

Return: None

Notes: This function will train a k-means classifier, using k clusters (k=number of classes to classify). It will train a model based on the source _src_ file passed in as parameter and save the trained model to the specified _model_loc_ parameter.


#### Predicting
`kmeans_predict(model_loc, input_data)`

Parameter(s):
* _model_loc_ : filename (with/without) path of the location of the trained model
* _input_data_ : name of csv file of string containing csv data to predict on

Return: A dictionary containing the following fields for each of the predicted data sets:
* RID of patient predicted on
* Original diagnosis (DXCHANGE) of patient
* Predicted diagnosis (DXCHANGE) of patient
* Probability of the predicted diagnosis

Notes: This function will load the pre-trained model passed as parameter and predict on new data sets using the pre-trained model.

### Deep Neural Network (DNN)

#### Training Diagnosis Classification
`keras_trainCN(src, model_loc, weights_loc)`

Parameter(s):
* _src_ : input csv file or string that contains the information to train the classifier.
* _model_loc_ : filename (with/without) path of the location to save the trained model
* _weights_loc_ : filename (with/without) path of the location to save the trained model weights

Return: None

Notes: This function will train a DNN classifier with 11 layers (1 input + 9 hidden +  1 output) on keras using tensorflow. It will train a model based on the source _src_ file passed in as parameter and save the trained model to the specified _model_loc_ parameter.

#### Predicting Diagnosis Classification
`keras_testCN(model_loc, weights_loc, input_data, appcontext)`

Parameter(s):
* _model_loc_ : filename (with/without) path of the location of the trained model
* _weights_loc_ : filename (with/without) path of the location of the trained model weights
* _input_data_ : name of csv file of string containing csv data to predict on
* _appcontext_ : application context if running from a web server

Return: A dictionary containing the following fields for each of the predicted data sets:
* RID of patient predicted on
* Original diagnosis (DXCHANGE) of patient
* Predicted diagnosis (DXCHANGE) of patient
* Probability of the predicted diagnosis

Notes: This function will load the pre-trained model passed as parameter and predict on new data sets using the pre-trained model.

#### Training Months-to-AD Classification
`keras_train_time(src, model_loc, weights_loc)`

Parameter(s):
* _src_ : input csv file or string that contains the information to train the classifier.
* _model_loc_ : filename (with/without) path of the location to save the trained model

Return: None

Notes: This function will train a DNN classifier with 11 layers (1 input + 9 hidden +  1 output) on keras using tensorflow. It will train a model based on the source _src_ file passed in as parameter and save the trained model to the specified _model_loc_ parameter.

#### Predicting Months-to-AD Classification
`keras_test_time(model_loc, weights_loc, input_data)`

Parameter(s):
* _model_loc_ : filename (with/without) path of the location of the trained model
* _weights_loc_ : filename (with/without) path of the location of the trained model weights
* _input_data_ : name of csv file of string containing csv data to predict on

Return: A dictionary containing the following fields for each of the predicted data sets:
* RID of patient predicted on
* Original diagnosis (DXCHANGE) of patient
* Predicted diagnosis (DXCHANGE) of patient
* Probability of the predicted diagnosis

Notes: This function will load the pre-trained model passed as parameter and predict on new data sets using the pre-trained model.