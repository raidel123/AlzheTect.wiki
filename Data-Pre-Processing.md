# Transforming The Data Set

Data pre-processing file: [splitdata.py](https://github.com/raidel123/AlzheTect/blob/master/trunk/src/utils/splitdata.py)

The original data set provided by ADNI (_TADPOLE_D1_D2.csv_) had to undergo several transformations in order to fit it properly to the classification models. The functions created to undertake the transformations are documented below, with a description of the functionality as well as any parameters required, and the returns for each. The functions in this file are not used by the model to classify, they were only used to extract relevant information prior to training and testing.

## Pre-Processing Interface

### Split Diagnosis Train-Test Data
`SplitTrainTestData4(indata, trainfile, testfile)`

Parameter(s):
* _indata_ : file to split, obtained from ADNI (TADPOLE_D1_D2.csv)
* _trainfile_ : name of csv file or path to file where to store the train data that has been split
* _testfile_ : name of csv file or path to file where to store the test data that has been split

Return: None

Notes:
* This function will save the results of the split to _trainfile_ and _testfile_ described in parameter(s).

### Split Months-to-AD Train Test Data 
`SplitTrainTestData5(indata, trainfile, testfile)`

Parameter(s):
* _indata_ : file to split, obtained from ADNI (TADPOLE_D1_D2.csv)
* _trainfile_ : name of csv file or path to file where to store the train data that has been split
* _testfile_ : name of csv file or path to file where to store the test data that has been split

Return: None

Notes:
* This function will save the results of the split to _trainfile_ and _testfile_ described in parameter(s).

## Helper Functions

### Convert Month Ranges to Classification Value
`Months_to_Classification(months)`

Parameter(s):
* _months_ : The number of months taken for the patients diagnosis to change from MCI to AD.

Return:
* An integer value between [0-3], depending on the number of months taken for the patients diagnosis to change from MCI to AD.

Notes: The return values: 
* 0 - Less than 12 months
* 1 - [12-24) months
* 2 - [24-36) months
* 3 - 36 or more months

### Test Results in Created Files (Developer Testing)
`ProcessForecast(indata)`

Parameter(s):
* _indata_ : name of csv file of string containing csv data

Return: None

Notes: Function just print test values for any type of query you would like to perform on the created train or test files.