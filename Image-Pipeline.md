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

For Patient A the data was not anonymized.

For Patient B we changed the values an anonymized the data.

Patient Name : PSCID + _ + CandID + _ + Visit_Label

Patient ID = PSCID

**Output**

The tarchive table was updated with the new values input.

The headers of the dicom images were also updated.

The data is now anonymized

logs : /usr/local/qctool/qctool.log

**Clicking Send Study will change the status to ready to transfert**

**changes PendingTransfer = 1 in tarchive table**

### D) Scripts to insert the images into the database

**Input**

A cron job will find in the tarchive table which dicom files needs to be process and send them to the last scripts

Oracle grid engine can be used to queue process so the server is well organize and wont overload.

This engine calls batch_uploads_tarchive which calls copy_and_process_tarchive and tarchiveLoader

in copy_and_process you have to set the input directory example :

`if cp /data/incoming/$tarchive $tempdir/`

tarchiveLoader is the script that interest us since it is where all process on files happen.

These paths need to be imported for it to find all libraries :

`export TMPDIR=/tmp`
`export PATH=/data/ndn/bin/mri:$PATH`
`export PERL5LIB=/data/ndn/bin/mri/uploadNeuroDB:$PERL5LIB`

**Output path**

The result of this script will be put in your output path which is set in your profile.
This path needs to be connected to the path JIV viewer will look for his files.

`$data_dir = 'path_in_loris_to_put_files_info'; # where the data goes

In your profile there is also a fucntion to get the Subject ID using rules.
This line tells it to take the first 8 letters to find the id using the patient id

`$subjectID{'PSCID'} =~ s/((\d){8})$//`

![form](https://github.com/stgeorgn/Loris-Trunk/blob/master/docs/wikiImages/tarchiveLoader.jpg?raw=true)


**1-** Makes the checksum of the file and compare it with the checksum before the transfer of the file

**2- **Find the center name ( ex: QUE) and the centerID ( ex: 1) and verify that the center name is valid

**3- **Using the PatientName and PatientID check in the database if that candidate exists.

    If setting enable creation of new candidate and candidate do not exist, create a new candidate.

**4- **Get the visitLabel from the PatientName, if it doesn't exist creat a new one, get the sessionID and put Scan_done = 'Y'

**5- **Insert info in the database

`$file->setParameter('ScannerID', $scannerID);`
`$file->setFileData('SessionID', $sessionID);`
`$file->setFileData('PendingStaging', $requiresStaging);`
`$file->setFileData('CoordinateSpace', 'native');`
`$file->setFileData('OutputType', 'native');`
`$file->setFileData('FileType', 'mnc');`

**6-** Check acquisition protocol ???

` my $acquisitionProtocol = &NeuroDB::MRI::identify_scan_db($center_name, $subjectIDsref->{'subprojectID'}, \$file, \$dbh);`

The MRI_PROTOCOL table is used at this steps and needs to be populate to get a result

To make it work the acquisitionProtocol must be set to something that exists in the mri_scan_type table

### Tools

**Dicom to Minc**

dcm2mnc folder1 folder2 

**Minc to Jiv**

source ~/tools/CIVET/Feb-2010-a/init.sh

~/minc2jiv.pl filename




