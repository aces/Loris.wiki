## Intro

Let's consider that we have a _**scanner**_ in the hospital network, a _**workstation**_ on the hospital network node and a _**loris**_ instance running on a server outside the network.

We will be using one computer to simulate this.

The workstation will be represented in /data/workstation/

## Profile setting

The configuration settings are done through a profile.

In our test case at the NeuroInfoCore : profile named [nicolas](https://github.com/stgeorgn/Loris-Trunk/blob/master/docs/wikiFiles/nicolas) was used, the profile needs to be placed in ~/.neurodb/

This profile contains :

1. Database settings
2. Tarchiveloader settings
3. Custom settings 

## Required software and libraries
### Software to be downloaded
- java with the swt package and mysql jdbc drivers
- DICOM Listener (3rd party software, available here: [[http://dicom.offis.de/dcmtk.php.en]])
- Perl libraries: libgetopt-tabular-perl, libmath-round-perl, time
- [Sun Grid Engine] (https://github.com/aces/Loris-Trunk/wiki/Sun-Grid-Engine)
- [DCMTK libraries] (http://dicom.offis.de/dcmtk.php.en)


### Software from the Montreal LORIS team
- [dicomSummary](https://github.com/stgeorgn/Loris-Trunk/blob/master/docs/wikiFiles/dicomSummary.zip),  set of scripts from MNI to process DICOM files
- [Java Anonymize Tool (qctool)](https://github.com/stgeorgn/Loris-Trunk/blob/master/docs/wikiFiles/qctool.zip), java software from MNI
- [MRI scripts](https://github.com/stgeorgn/Loris-Trunk/blob/master/docs/wikiFiles/mri.bin.tar.gz), used for last part of the pipeline
- a profile placed in ~/.neurodb/profile and .bictransfer in ~/.bictransfer


## Recommended directory structure

**/data/**: This is the root directory, containing everything else:

**/data/workstation/**: This is a directory that stores everything that would happen on a workstation, so that you have it all in one place.

**/data/workstation/uploads/**: This stores the files that were uploaded from the scanner

**/data/workstation/library/**: This stores the files after the DICOM listener has processed them from the uploads directory

**/data/incoming/**: This stores the equivalent of DICOMs copied from the workstation to the server. There'll be some duplication of files, but the advantage is that then you have everything that's passed the Java Anonymize Tool in one place.

**/data/ndn/bin/**: This stores the CIVET quarantine, which includes all the scripts that are needed for working with the MINCs.

**/data/ndn/data/**: this stores all the converted MINCs and jivs and pics

### Location of various MNI scripts

**/data/workstation/dicomSummary/** : dicomSummary

**/data/workstation/qctool/** : Java Anonymize Tool

**/data/ndn/bin/mri/** : MRI scripts

# Pipeline parts

## A) Scanner to Workstation

Case 1: Scanner sends the dicom files to the workstation

Case 2: Dicom files are uploaded by a user _(we are using this case)_



 ![form](https://github.com/stgeorgn/Loris-Trunk/blob/master/docs/wikiImages/lorisPipeline/lorisPipeline1a.jpg?raw=true)

In both cases, the data is placed in the uploads directory. A cron job listens for new files in this directory, process them with dcmtk toolkit and moves them to the library directory. dcmconv can be used to make sure the headers are in correct order and that the file is valid.


 ![form](https://github.com/stgeorgn/Loris-Trunk/blob/master/docs/wikiImages/lorisPipeline/lorisPipeline1c.jpg?raw=true)

## B) Generating the Tarchive

**_Schematic_**

![form](https://github.com/stgeorgn/Loris-Trunk/blob/master/docs/wikiImages/lorisPipeline/lorisPipeline2.jpg?raw=true)

_**Details**_

`cd /data/workstation/dicomSummary/`

`./dicomTar.pl /data/workstation/library /data/workstation/library -database -profile nicolas`

Note : the tables tarchive_files and tarchive_series are also populated

Here is an example of the values inserted in the tarchive table (extracted from DICOM headers):

PatientID = 888, PatientName = TEST^KEVIN, PateintDoB = 1982-12-14, PatientGender = M, md5sumArchive =  5ee62a8..., ArchiveLocation : data/workstation/library/DCM_2006-07-04_NA092_T1.tar, ScannerManufacturer : SIEMENS, etc......

**The PatientID and PatientName are not anonymized at this stage**

## C) Java Anonymize Tool (qctool)

The file Config.java is the configuration file, it contains database settings (encrypted), rules for the patient name and more.

The Java Anonymize Tool was set up using the source code so we can easily modify it if necessary and recompile. For instance, the expected headers are hard-coded in various Java Classes but, since DICOM headers are not standardized, the hard-coded values might need to be changed and the Java Anonymize Tool recompiled (eg. 'patients name' vs 'patient name').

To start the Java Anonymize Tool, use this command:

`/data/workstation/qctool/qctool`

When launched remotely, the Java Anonymize Tool requires an X Server running so that the applet window can pop-up:

`/data/workstation/qctool/qctool -X`

_**Input**_

The dicom input files are found using the tarchive database table and listed in the java applet (screenshot below).

**Before anonymization process.**

![form](https://github.com/stgeorgn/Loris-Trunk/blob/master/docs/wikiImages/lorisPipeline/lorisPipeline3.png?raw=true)

**After anonymization process.**

![form](https://github.com/stgeorgn/Loris-Trunk/blob/master/docs/wikiImages/lorisPipeline/lorisPipeline4.png?raw=true)

Patient Name : PSCID + _ + CandID + _ + Visit_Label

Patient ID = PSCID

Save Changes : Updates the file headers and database value with the new values.

Send Study : Changes PendingTransfer = 1 in tarchive table

_**Output**_

The tarchive table was updated with the new values input.

The headers of the dicom images were also updated.

The data is now anonymized.

logs : /usr/local/qctool/qctool.log

### Java Anonymize Tool possible problems

1-

`Exception in thread "main" java.lang.UnsatisfiedLinkError: no swt-gtk-3555 or swt-gtk in swt.library.path, java.library.path or the jar file`

If you get this error, it means you are missing libswt-pi-gtk-3555.so and libswt-gtk-3555.so. Those 2 files are referenced by jars inside the Java Anonymize Tool. They should be placed in /usr/bin/jni. You usually get these files when you get the swt package. The external jar file named swt needs them. [libswt-pi-gtk-3555.so](https://github.com/stgeorgn/Loris-Trunk/blob/master/docs/wikiFiles/libswt-pi-gtk-3555.so) [libswt-gtk-3555.so](https://github.com/stgeorgn/Loris-Trunk/blob/master/docs/wikiFiles/libswt-gtk-3555.so)

2-

Some profile names are hard-coded in the java code, we had to replace profile ibis with the profile nicolas.

SeriesInfoWidget.java, line 204

`String[] command = {"updateHeaders.pl", "-verbose", "-database", "-profile", "ibis", "-series", Integer.toString(series.seriesNumber)`

StudyInfoWidget.java, line 308

`String[] command = { "updateHeaders.pl", study.getPath(), "-verbose", "-database", "-profile", "ibis", "-set"`

change profile from .bictransfer to right one

in sendStudy.pl line 6

3- 

Many paths in the Java Anonymize Tool code are hard-coded and need to have values changed from /usr/local/qctool to /data/workstation/qctool, if you put your qctool at that location. 

QcTool.java, line 26

logconfig.property,  line 10

qctool, all paths

4-

You also need to change the paths from /usr/local/dicomSummary to /data/workstation/dicomSummary

displaySeries.pl, line 15

displaySeriesInImageJ.pl, line 14

storeStudy.pl, line 20, line 33



## C) Workstation to LORIS server

_**Input**_

A cron job regularly checks the tarchive table for dicom files with PendingTransfer = 1.

_**Output**_

The tarchives are copied from /data/workstation/library/ to /data/incoming/.

## D) Inserting the images into LORIS

_**Pre-requisites**_

These paths need to be exported to the environment variables to locate all libraries :

`export TMPDIR=/tmp`

`export PATH=/data/ndn/bin/mri:$PATH`

`export PERL5LIB=/data/ndn/bin/mri/uploadNeuroDB:$PERL5LIB`

The files generated by this script will be put in your output path ($data_dir) which is set in your profile.
This path should be the same in you [JIV viewer settings](https://github.com/aces/Loris-Trunk/wiki/Jiv-viewer).

_**Input**_

Sun Grid Engine (SGE) can be used to listen to new files copied in /data/incoming/ and process so the server is well organized and won't overload. To see information on how to install SGE follow this link : [https://github.com/aces/Loris-Trunk/wiki/Sun-Grid-Engine](https://github.com/aces/Loris-Trunk/wiki/Sun-Grid-Engine)

This engine calls batch_uploads_tarchive which calls copy_and_process_tarchive and tarchiveLoader.

tarchiveLoader is the main script where all file processing happens.


![form](https://github.com/stgeorgn/Loris-Trunk/blob/master/docs/wikiImages/lorisPipeline/lorisPipeline5.jpg?raw=true)


**1-** Makes the checksum of the file and compare it with the checksum before the transfer of the file

**2-** Find the center name (ex: QUE) and the centerID (ex: 1) and verify that the center name is valid 

**table psc**

**3-**  Use file headers to see if the scanner is register in the database. 

` if ($register_new) { $scanner_id = registerScanner($manufacturer, $model, $serialNumber, $softwareVersion, $centerID, $dbhr) unless $scanner_id };`

If the scanner doesn't exist 2 outcomes are possible: if the variable $register_new was set to true in your config file add the scanner in the database, if not give an error no scanner found.

**table mri_scanner**


**5-** Using the PatientID check in the database if that candidate exists.

In your profile there is also a function defining the Subject ID. It has to match the PSCID entered using the Java Anonymize Tool.
This line tells it to take the first 8 letters to find the id using the patient id.

`$subjectID{'PSCID'} =~ s/((\d){8})$//`

If setting enable creation of new candidate and candidate do not exist, create a new candidate.

**table candidate**

**6-** Get the visitLabel from the PatientName, if it doesn't exist creat a new one, get the sessionID and put Scan_done = 'Y'

**table visit_label**, **session**

**9-** Check if duplicate exists in the database

**table parameter_file**

**10-** Insert info in the database

`$file->setParameter('ScannerID', $scannerID);`

`$file->setFileData('SessionID', $sessionID);`

`$file->setFileData('PendingStaging', $requiresStaging);`

`$file->setFileData('CoordinateSpace', 'native');`

`$file->setFileData('OutputType', 'native');`

`$file->setFileData('FileType', 'mnc');`

**11-** Check acquisition protocol

`my $acquisitionProtocol = &NeuroDB::MRI::identify_scan_db($center_name, $subjectIDsref->{'subprojectID'}, \$file, \$dbh);`

The **mri_protocol** table is used at this steps and needs to be populate to get a result (for now our table it is empty)

To make it work the acquisitionProtocol must be set to something that exists in the mri_scan_type table

then in the profile you can set accepted protocols

`sub isFileToBeRegisteredGivenProtocol {`
    `my $acquisitionProtocol = shift;`
    `if($acquisitionProtocol eq 't1' or $acquisitionProtocol eq 't2' or $acquisitionProtocol eq 'pd' or $acquisitionProtocol eq 'mrs' or $acquisitionProtocol =~ /despot/) {`
        `return 1;}`
`return 0;}`

**table mri_scanner**, **mri_protocol**, **mri_scan_type**

## Tools

**Dicom to Minc**

`dcm2mnc folder1 folder2`

**Minc to Jiv**

`source ~/tools/CIVET/Feb-2010-a/init.sh`

`~/minc2jiv.pl filename`

**To view Dicom Headers**

`dcmdump file.dcm`

### CentOS install

I needed to install [imagemagick](http://www.imagemagick.org/script/index.php) and many others classes were missing. I references all classes in CIVET to make it work. DCMTK needs to be referenced.