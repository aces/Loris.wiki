### Settings

Lets take into account we have a scanner and loris running on a server (no workstation on the hospital network)

We also be using some configuration files :

A- profile configuration

In our case : profile named nicolas was used, the profile need to be placed in ~/.neurodb/nicolas

This profile contains :

1- Database settings

2- Tarchiveloader settings

3- Custom settings

### A) Scanner to Loris (not done for now)

   1. A scan is taken and put into : /data/workstation/uploads/
   2. dcmtk listen on /data/workstation/uploads/ pick up any new files, process them and move them to the /data/workstation/library

??? storescp is the program which is part of the dicom toolkit which listens on a port for data from the scanner. 

### B) Script before Qctool

Make sure packages libgetopt-tabular-perl and libmath-round-perl are install.

Since part A is not done for now use a script to process and place our file into /data/workstation/library (???)

![form](https://github.com/stgeorgn/Loris-Trunk/blob/master/docs/wikiImages/b.jpg?raw=true)

A script named “dicomTar.pl” is run (/usr/local/dicomSummary/dicomTar.pl)

`./dicomTar.pl /wherever/your/dicoms/are /data/workstation/library -database -profile profile_name`

`cd /usr/local/dicomSummary/`

`./dicomTar.pl ~/NA092_T1/ /data/workstation/library -database -profile nicolas`

Also to Note : table tarchive_files and tarchive_series are also populated

Here is an example of the database values found in the inserted row in tarchive :

PatientID = 888, PatientName = TEST^KEVIN, PateintDoB = 1982-12-14, PatientGender = M, md5sumArchive =  5ee62a8...,, SourceLocation= /home/nicolas/NA092_T1, ArchiveLocation : data/workstation/library/DCM_2006-07-04_NA092_T1.tar, ScannerManufacturer : SIEMENS, etc......

**The PatientID and PatientName was not anonymized at this stage**

### C) Qctool

**Input**

The dicom input file is found using the tarchive table.

The file Config.java is the configuration file, it contain database setting, rules for the patient name and more.

The Qctool was set up using the source code so we can easily enter the code and change it if necessary and recompile.

Using this command

`install_directory/qctool/qctool`

Will call the java code to start the qctool.

![form](https://github.com/stgeorgn/Loris-Trunk/blob/master/docs/wikiImages/d.jpg?raw=true)


