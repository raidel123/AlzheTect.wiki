# Data Storage

Database file location: [AlzheTect/trunk/src/sqldb](https://github.com/raidel123/AlzheTect/tree/master/trunk/src/sqldb)

## Database Information

An SQL database was created to hold all the information necessary to train and test the models as well as other pertinent data regarding the data set studied. In particular 3 tables are stored in the database:

1. **patients**: Contains all longitudinal information provided by ADNI, for all patients tested. The table contains a 
total of 1577 entries, each entry with 1907 features (columns). Each entry is a unique patient, so there were a total of 1577 unique patients used for this study. Out of the total 1577 entries, the patients were distributed as follows: _CN (423)_, _MCI (483)_, _AD (332)_, and _MCI-to-AD (339)_. Also, entries are already classified, the category they are classified under is 'DXCHANGE'. This table contains the same content as the files [AlzheTect/trunk/src/train](https://github.com/raidel123/AlzheTect/tree/master/trunk/src/train) and [AlzheTect/trunk/src/test](https://github.com/raidel123/AlzheTect/tree/master/trunk/src/test) combined.

2. **patient_dicts**: Contains a description of all the features (columns), which are obtained from the _patient_ table. In particular the fields: _FLDNAME_ and _TEXT_, can be used to obtain the description of any feature. FLDNAME refers to the feature name, and TEXT refers to the description of that field. (ex. query: "SELECT TEXT FROM patient_dict where FLDNAME='RID'")

3. **selected_features**: 

## Connect to the database

The tables can be accessed through a database connector 