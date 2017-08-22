**[[HOME|Home]]** > **[[SETUP|Setup]]** > **[[IMAGING DATABASE|Imaging Database]]**

***

1. [Install the imaging pipeline codebase](#1-install-the-imaging-pipeline-codebase)
2. [Set up imaging insertion scripts](#2-set-up-imaging-insertion-scripts)
3. [Executing and Troubleshooting the imaging insertion scripts](#3-executing-and-troubleshooting-the-imaging-insertion-scripts)
4. [Imaging Uploader](#4-imaging-uploader)
5. [Queue Manager](#5-queue-manager-optionalrecommended)
6. [Email Notifications](#6-email-notifications)
7. [Visualization: BrainBrowser](#7-visualization-brainbrowser)
8. [Quality Control within the Imaging Browser](#8-quality-control-within-the-imaging-browser)
9. [Anonymization](#9-anonymization)
10. [Post-processing (CBRAIN)](#10-post-processing-cbrain)

***

   LORIS' Imaging insertion pipeline is composed of several Perl-based scripts and configuration files, which are housed in the [Loris-MRI git repo](https://github.com/aces/Loris-MRI).  With modifications, it can handle any modality of imaging data, and by default is designed for DICOM MRI data collected by a longitudinally-organized multisite study with a defined data acquisition protocol.  

   [View recent schematic for the **LORIS Imaging insertion pipeline flow**](https://demo.loris.ca/LORIS_Imaging_Pipeline_flowchart_ZM_20150608.png)

Each new instance of LORIS will require some customization in these scripts in order to run the Imaging insertion pipeline, including the Imaging Uploader.  For projects with multiple modalities of imaging data, and/or heterogeneous data collection, further customization and development of these scripts will be required. 

**Formats:** By default, all DICOMS are converted both to [MINC](https://www.mcgill.ca/bic/software/minc) and NIfTI formats by LORIS' imaging insertion pipeline. After installation, conversion to NIfTI can be disabled (or re-enabled) in the _prod_ file via the variable _$no_nii_. (To disable, set $no_nii = 1;) 

### 1) Install the [imaging pipeline codebase](https://github.com/aces/Loris-MRI)

   Please follow [Readme in the Loris-MRI git repository](https://github.com/aces/Loris-MRI). 



   **CentOS** installations: please also see [[CentOS Imaging installation transcript]]

#### Installation Troubleshooting Notes 
Configuration details are described in the [Loris-MRI Readme](https://github.com/aces/Loris-mri/tree/master). Key points to verify: 
```
1. /data/* subdirectories were created by the imaging install script. 
If not, it may be due to root:root ownership of the /data/ mount on your system.  
Ensure these subdirectories are created manually, particularly:
/data/$PROJ/data/* /data/$PROJ/bin/mri/ and /data/incoming/

2. /data/$PROJ directory and subdirectories must be readable and executable by the Apache linux user.  It may also help to ensure the /data/ mount is executable.  
```
* Depending on your operating system, some dependencies might be missing. During initial troubleshooting of the imaging pipeline, note any related error messages (e.g. `install_driver(mysql) failed: Can't locate DBD/mysql.pm`) and install missing packages as needed (e.g. `sudo apt-get install libdbi-perl`). 

* If your MINC toolkit is older than 1.9.14 and your scans have no Date of Birth value, you may see an _age unit error_ during DICOM to MINC conversion. Instructions for compiling a more recent version available on [MNI-BIC GitHub](https://github.com/BIC-MNI/minc-toolkit-v2).

### 2) Set up imaging insertion scripts

   Before attempting to run these Perl-based scripts on raw DICOM files, first configure LORIS for the imaging pipeline: 

   1. #### Populate Loris database tables for MRI parameters

      1. ##### psc table

         The MRI_alias field must be populated for each site contributing scans for its candidates

      2. ##### mri_protocol table

         Populate with one entry for every (type of) acquisition in the study protocol. Ranges of values (e.g. TE) are permitted. Scan_type column must match id from mri_scan_type table (e.g. t1=44), which was populated by default (fmri/bold entries should be added).   Note:  Do not include hyphens, spaces or periods in your mri_scan_type.Scan_type column values.

        * Note as of [Loris 16.1](https://github.com/aces/Loris-MRI/releases), an option exists to force-load an MRI acquisition for a specified scan type, regardless of defined protocol checks.  See [Loris-MRI PR#141](https://github.com/aces/Loris-MRI/pull/141) for more information.

      3. ##### Visit_Windows table

         Since the MINC insertion script checks the visit label against the Visit_Windows table, please ensure this table is fully populated.  Please see [Loris Setup: Visit Windows](https://github.com/aces/Loris/wiki/Project-Customization#iv-visit-windows)
 
   2. #### Identifying scan types

      Modify the imaging pipeline configuration file called /data/$PROJ/bin/mri/dicom-archive/.loris_mri/prod  : 

      In the subroutine isFileToBeRegisteredGivenProtocol, modify the if statement to include all modalities. Labels must match Scan_type values in the mri_scan_type table:

      ```
      if($acquisitionProtocol eq 't1' or $acquisitionProtocol eq 't2' or $acquisitionProtocol eq 'dti' or $acquisitionProtocol eq 'bold' or $acquisitionProtocol =~ /fmri/) { return 1; }
      ```

   3. #### DICOM header masking/anonymizing:

      In the Configuration module, section "DICOM Archive" settings, enter regex patterns which will detect and mask identifying information in the PatientID and PatientName DICOM header fields, when displayed in the DICOM Archive module.  Additional regex fields in this Configuration section enable identification of living and Lego phantom scans.

      > Note: Host and main project URL fields in Configuration module (within the "WWW" settings section) may default to localhost, requiring modification.

### 3) Executing and troubleshooting the imaging insertion scripts 

   For projects using the Imaging Uploader front-end module, see [Imaging Uploader](#4-imaging-uploader) section on configuring and running the Imaging pipeline together with the Imaging Uploader.   Note the Imaging pre-processing and insertion pipeline has been designed by default for MRI, and assumes raw DICOM data insertion.  
As a first troubleshooting step, please verify [imaging installation setup/configuration](https://github.com/aces/Loris/wiki/Imaging-Database#installation-troubleshooting-notes).  

#### One-step pipeline execution
   As of _[Loris 16.1](https://github.com/aces/Loris-MRI/releases/)_, a single script is provided to run the imaging pre-processing and insertion pipeline sequence in one step ([details: MRI-PR#133](https://github.com/aces/Loris-MRI/pull/133)) 
   ```bash 
   cd /data/$PROJ/bin/mri
   ./batch_uploads_imageuploader -profile prod < imageuploader_list >log_batch_imageuploader.txt 2>&1 
   ```

The input file ```imageuploader_list``` is a text file and must be structured as one line per dataset (example for 2 entries shown below).  Each line (for each scanset) consists of space delimited 1) the full path to the DICOM zipped scanset, 2) _Y_ or _N_ depending on whether the scan is for a phantom or not, and 3) patient name following the PSCID_CandID_VisitLabel Loris convention for real candidates and left BLANK for phantoms.

An example of uploading 2 entries/scans to be uploaded (one human subject and one phantom):
```
    /data/incoming/PSC0001_123457_V1.tar.gz N PSC0000_123456_V1
    /data/incoming/Lego_Phantom_MNI_20140101.zip Y
```

#### Multi-step pipeline execution
Projects wishing to customize the execution of pipeline steps can run the following scripts in sequence:  
   > See also **[2015 Imaging Pipeline Flow Schematic](https://demo.loris.ca/LORIS_Imaging_Pipeline_flowchart_ZM_20150608.png)** and [older UML diagrams of MRI and DICOM tar pipeline](https://github.com/aces/Loris-MRI/wiki/Loris-MRI-imaging-tables-schema-(ERD)) 

   - **dicomTar.pl**: Tars DICOMs into /data/$PROJ/data/tarchive and loads the tarchive table with DICOM header data.  

E.g. Sample command to load a pre-registered subject visit from site DCC, given a DICOM dataset organized under $IncomingPath/PSCID_DCCID_VisitLabel :

   ```bash
cd /data/$PROJ/bin/mri
dicom-archive/dicomTar.pl /data/$PROJ/data/incoming/DCC0001_513066_V01 /data/$PROJ/data/tarchive -verbose -clobber -database -profile prod -centerName DCC -mri_upload_update  > yourLogFile1.txt 2>&1 
   ```
   - **tarchive_loader** script (or [batch_uploads_tarchive](other-imaging-scripts)): loads imaging datasets, runs minc conversion and stores header information into the files and parameter_file tables; Creates candidate sessions if none exists.  

   ```bash
cd /data/$PROJ/bin/mri
uploadNeuroDB/tarchiveLoader -globLocation -profile prod  /data/$PROJ/data/tarchive/DCM_2009-03-19_DCC0001_513066_V01.tar > _yourLogFile2.txt_  2>&1
   ```

#### Verify loaded images
Once an MRI scan session has been inserted, you should see a link in the Imaging Browser main page to the dataset, as well as a link from the Dicom Archive module "View Images". If you cannot download Mincs or Dicoms, ensure that the /data/_$project_/data/assembly directory and subdirectories are executable. 

Verify in the Imaging Browser's View Session page that a jpg showing 3 slice orientations displays properly; if not, verify your permissions and restart apache:

   ```bash
sudo chmod o+r /data/$PROJ/bin
sudo chmod o+r /data/$PROJ/data 
sudo service apache2 restart
   ```

#### Log files

Error and output messages from the imaging insertion scripts are logged in files created under the /data/$PROJ/data/logs/ directory. To view messages from the last script run, consult the most recent log file modified in this directory. These log files reference an _uploadID_ used to identify each imaging dataset -- consult the mri_upload database table to look up which uploadID has been assigned to your scans. 

***Caveat*** When the imaging insertion pipeline is auto-launched by the Imaging Uploader module, the pipeline scripts' log files are output to /tmp/ and deleted. To avoid deletion, edit the Server Processes Manager function [deleteProcessFiles()](https://github.com/aces/Loris/blob/master/modules/server_processes_manager/php/AbstractServerProcess.class.inc#L521) to return false instead of true.

#### Protocol Violations

Scans whose parameters can't be matched against the `mri_protocol` table during the imaging insertion process, will be flagged as protocol violations and will not have their minc/nifti volumes loaded in the database.  Review these in the front-end _Mri Violations_ module (Imaging menu). The type of error (scan identification, protocol violation) will be listed.

##### Bypassing protocol violation checks

For cases when a scan has triggered a protocol violation, the minc volume can be force-loaded into LORIS by running: 

```bash
uploadNeuroDB/minc_insertion.pl -acquisition_protocol t2w -bypass_extra_file_checks -create_minc_pics -profile prod -globLocation -force  -tarchivePath _/data/project/dataTransfer/library/2009/DCM_2009-09-25_project_20110214_185904581.tar_ -mincPath _/data/project/data/trashbin/TarLoad-3-34-pVzGC5/xxx0067_703739_v12_20090925_222403_18e1_mri.mnc_
```

Note carefully the following arguments: 
* _acquisition_protocol_ : must be a known scan type according to the `mri_scan_type` table
* _tarchive_Path_ : the DICOM tarball
* _mincPath_ : note this file may haven placed in the trashbin directory

See also: [MRI-PR#141](https://github.com/aces/Loris-MRI/pull/141) for more examples.

#### Re-running the Imaging pipeline

> When the need arises to re-load imaging data in LORIS, it is generally not sufficient to just re-run the minc/nifti loading step (tarchiveLoader or batch_uploads_tarchive). [The pipeline steps](#multi-step-pipeline-execution) must be re-run starting with dicomTar.pl. 

In general, to re-load an imaging dataset through the pipeline from start (from dicomTar.pl) -- Ensure entries from the previous attempt to load the dataset have been removed from the following database tables: 
* parameter_file
* tarchive
* mri_acquisition_dates
* files (best to delete from this table last)
* session - _not recommended_ - only if necessary, and only if no other data is associated to this session e.g. on the Behavioural side of Loris. 

It is also recommended to remove from the tarchive directory the last generated *.tar package for this dataset. 

If any Quality Control flags or comments exist for these scans, you may also wish to delete specific records from files_qcstatus and the mri_feedback_* tables.


For backing up, re-labelling and re-loading MRI datasets with QC information, see [Beta Tutorial](https://github.com/aces/Loris/wiki/Reloading-MRI-data-for-mislabelled-session)

#### Multiple scanner datasets per session 

In cases where a subject was scanned in two scanner sessions within a single study Timepoint, both datasets should be loaded and associated to the same visit label / session table record. Create separate tarchives for each DICOM dataset upload each to the same visit.  

### 4) Imaging Uploader

   The Imaging Uploader provides a user-friendly interface for transferring an imaging dataset to the Loris server, before it is handled by the imaging pre-processing and insertion pipeline scripts.  

Note that once the data is uploaded onto your Loris server, the Imaging Uploader will _not_ by default automatically launch the imaging pipeline scripts to preprocess, validate and insert the data into the database.  The Imaging AutoLaunch feature can be used to automatically run these imaging pipeline scripts, or a cronjob can be used to run the scripts.

For initial setup and configuration, it is recommended to launch the imaging pipeline via the back-end for each uploaded dataset.  Note that your _lorisadmin_ user must also be part of the apache group (e.g. www-data). 

#### Configuration
   To use the Imaging Uploader (formerly MRI Upload) module for upload and insertion of scans via a browser, first please follow the [Imaging Uploader Readme](https://github.com/aces/Loris/blob/master/modules/imaging_uploader/README.md). 
Please note this file is stored under the modules/imaging_uploader directory in the Loris codebase.

   Second, in the Configuration module in the Loris front end: 

   Study section:  Set _ImagingUploader Auto-Launch_ as desired.  For initial data upload troubleshooting, it is set to "No" by default.

   Paths section: 
* _LORIS-MRI code_ : /data/$PROJ/bin/mri/
* _MRI-Upload Directory_ :  /data/incoming/
* _Images_ /data/$PROJ/data/

Third, note carefully the configuration settings for apache, unix user accounts, and directories described in [Loris-MRI Installation Readme](https://github.com/aces/Loris-mri/tree/master).  After any modifications, ensure you restart apache.  

**Missing visit label options?** The Imaging Uploader's Visit label options are drawn from the list of all timepoints registered in the database _where CenterID != 1_ (this CenterID [is reserved for DCC candidates](https://github.com/aces/Loris/wiki/Project-Customization#4-define-study-sites)).  If you do not see a particular visit label option in the Uploader's dropdown select, simply create a new timepoint for any (non-DCC) candidate with that visit label (via Candidate menu, Access Profiles). The visit label should then automatically appear in the Uploader's dropdown options. 

### Post-Upload: Pre-processing and Insertion into Loris

   After an imaging dataset is uploaded to the Loris server, run the script _imaging_upload_file.pl_ to run the pre-processing and insertion pipeline scripts that load the imaging data into the Loris database tables. 
Provide the upload_id value and uploaded dataset name (e.g. 608, AAA0001_513067_V01.zip):
``` bash
    cd /data/$PROJ/bin/mri
    uploadNeuroDB/imaging_upload_file.pl -profile prod -verbose -upload_id 608 /data/incoming/AAA0001_513067_V01.zip 
```

See also: [Logs](#log-files)

#### Troubleshooting Insertion of uploaded datasets
If upload was successful but issues were encountered with the imaging insertion pipeline scripts:
* CentOS: check for additional dependencies/configurations (e.g. Dicom Dictionary path) in the detailed [CentOS Imaging Installation transcript],
* Manually re-run the entire pipeline sequence using _[imaging_upload_file.pl](#post-upload-pre-processing-and-insertion-into-loris)_ 
* For further information on the scripts also see [Imaging Insertion Pipeline Troubleshooting](#3-executing-and-troubleshooting-the-imaging-insertion-scripts) steps. 
* If one of the final steps such as the MINC conversion is failing, you may wish to just re-run the tarchiveLoader script. 
* See also [re-running the Imaging pipeline](#re-running-the-imaging-pipeline) section for troubleshooting information.   

### Setting up Imaging AutoLaunch

_Note: This feature is in Beta_

The Configuration module (Study section) features a "Imaging Uploader Autolaunch" setting which is set to No for new installation of Loris, so that initial pipeline setup and troubleshooting can be supervised manually.  Once the pipeline is configured and running smoothly, this setting may be used to run the Imaging Upload and insertion pipeline in one step, with a few additional modifications.

#### Server Processes Manager

The Server Processes Manager module (Admin menu) shows all server jobs launched by Imaging Uploader to run the imaging insertion pipeline on an uploaded MRI dataset. Paths to the Stdout and Stderr log files and Exit Code file generated by each job are indicated. The Exit Code file contains a descriptive message regarding the exit status of the job.  

By default these log files are output to /tmp/ and deleted. To avoid deletion, edit [deleteProcessFiles()](https://github.com/aces/Loris/blob/master/modules/server_processes_manager/php/AbstractServerProcess.class.inc#L521) to return false.  (See also: [Logs](#log-files)). 

### 5) Queue Manager (optional/recommended)

   Installing Sun GridEngine (SGE) is useful for managing the server processing load for all scripts. 

### 6) Email Notifications

   Installing a mail server is recommended, as the LORIS Imaging pipeline by default attempts to send notifications about completed or failed uploads.

### 7) Visualization: [BrainBrowser](https://brainbrowser.cbrain.mcgill.ca/)

   [BrainBrowser](https://brainbrowser.cbrain.mcgill.ca/) comes embedded within LORIS.  

   Note: /data/$PROJ directory and subdirectories must be readable and executable by the Apache linux user.

   1. #### 2D Volume viewer

      Verify in the Configuration module under "Path settings" that the "Path to MINC files" has been configured correctly. By default this path is set to /data/$PROJ/data/ - set during the imaging_install.sh run.  MINC Apache’s path configuration for mincs should be verified as well in the Configuration module. There may be compatibility issue with older graphics cards.
 
   2. #### 3D Surface viewer:

      A web-enabled viewer for real-time exploration of 3D images.

   > **Note:** If database queries appear, image volumes will not display properly in the Imaging Browser.

### 8) Quality Control within the Imaging Browser

   The Imaging Browser enables web-based Quality Control (QC) of imaging data, viewable in 3D space for ease of examination. QC flags, comments and statistics are fully integrated and can be enabled by:
Grant QC permissions in User Accounts (or add 'mri_feedback' permission in user_perm_rel table). 
Scan types will be populated automatically once images are inserted in the database.
QC comments should already be enabled via the feedback_mri_comment_types table. 

### 9) Anonymization

   All DICOM data transferred to the DCC must be free of any identifying information (e.g. patient name). A tool can be provided to the sites to facilitate anonymization. Please contact the LORIS team for details.

### 10) Post-processing (CBRAIN)

   LORIS is agnostic to external processing pipelines. Contact us for more information about CBRAIN links.

**[[NEXT: (5) LORIS Modules|LORIS-Modules]]**