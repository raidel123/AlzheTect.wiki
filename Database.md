# Data Storage

Database file location: [AlzheTect/trunk/src/sqldb](https://github.com/raidel123/AlzheTect/tree/master/trunk/src/sqldb)

## Database Information

An SQL database was created to hold all the information necessary to train and test the models as well as other pertinent data regarding the data set studied. The 3 tables are stored in the database are:

**patients**: Contains all longitudinal information provided by ADNI, for all patients tested. The table contains a 
total of 1577 entries, each entry with 1907 features (columns). Each entry is a unique patient, so there were a total of 1577 unique patients used for this study. Out of the total 1577 entries, the patients were distributed as follows: 
* _CN (423)_ 
* _MCI (483)_ 
* _AD (332)_
* _MCI-to-AD (339)_

Also, entries are already classified, the category they are classified under is 'DXCHANGE'. This table contains the same content as the files [AlzheTect/trunk/src/train](https://github.com/raidel123/AlzheTect/tree/master/trunk/src/train) and [AlzheTect/trunk/src/test](https://github.com/raidel123/AlzheTect/tree/master/trunk/src/test) combined.

**patient_dicts**: Contains a description of all the features (columns), which are obtained from the _patient_ table. This table can be used to obtain the description of any feature. In particular the fields: 
* _FLDNAME_
* _TEXT_  

FLDNAME refers to the feature name, and TEXT refers to the description of that field. 

Example Query:
`SELECT TEXT FROM patient_dict where FLDNAME='RID'`

**selected_features**: 
This table contains the most important features, selected by a random forest classifier, that will improve the results of the classifiers. The table contains 3 fields: 
* _Field_Name_
* _Measurement_Type_
* _Description_

## Connect to the database

The tables can be accessed through a database connector: [dbconnect.py](https://github.com/raidel123/AlzheTect/blob/master/trunk/src/utils/dbconnect.py)

The following examples illustrate how to use the util dbconnect.

### Open Connection

`conn = OpenConnection(db_file="sqldb/alzhetect.db")`

Parameter(s):
* _db_file_ : path to database file to open

Return: 
* sqlite3 connection to db file

### Add Table From CSV
`AddTableCSV(conn=conn, table_name="patients", csvfile="train/TADPOLE_train_MCI.csv", if_exists='replace')`

Parameter(s):
* _conn_ : opened connection to db (obtained from OpenConnection())
* _table_name_ : specify the name of the table to add to database
* _csvfile_ : specify the csv file to add the the database table_name
* _if_exists_ : (append, replace) : specify what to do if the table_name already exists in DB 

Return: None

### Query the Database
`QueryDB(query="SELECT * FROM selected_features", conn=conn)`

Parameter(s):
* _conn_ : opened connection to db (obtained from OpenConnection())
* _query_ : query the database with any custom query, as a string

Return:
* Results from querying the db as a pandas dataframe.

### Close Connection
`CloseConnection(conn=conn)`

Parameter(s):
* _conn_ : opened connection to db (obtained from OpenConnection())

Return: None

Notes: 
* Always remember to close an opened connection.