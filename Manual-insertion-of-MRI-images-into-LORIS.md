The initial database is mostly empty so we need to manually populate all tables that serve as parameters.

### 1- One time insertions

For t1, t2 and dti images:

`INSERT INTO mri_scan_type (ID, Scan_type) VALUES (44, 't1w'), (45,'t2w'), (48, 'dti');`

There are 2 things to input in the parameter_type table:

`INSERT INTO parameter_type (Name, Type, Queryable) VALUES ('Selected', 'varchar(10)', 0);`

`INSERT INTO parameter_type (Name, Type, SourceFrom, Queryable) VALUES('check_pic_filename', 'text', 'parameter_file', 0);`

### 2- Each time you add a new file

The "file" table is where all the details of a file are kept.

`INSERT INTO files (SessionID, File, CoordinateSpace, OutputType,AcquisitionProtocolID, FileType, InsertTime) VALUES (1,'/full/path/to/mnc.mnc', 'native', 'native', 44, 'mnc', now());`

SessionID : ID from the session table for the candidate

File : path to your file

CoordinateSpace and OutputType : native

AcquisitionProtocolID : match an id of ( t1, t2, dti ...)

FileType : type of file (MINC->"mnc")


`INSERT INTO parameter_file (FileID, ParameterTypeID, Value) VALUES (1, 2235, 'filename.jpg');`

FileID : file ID from record inserted above

ParameterTypeID : the id given of the 'check_pic_filename' parameter_type

value : name of the jpg


This needs to be added once per session:

`INSERT INTO mri_acquisition_dates (SessionID, AcquisitionDate) VALUES (1, now());`

