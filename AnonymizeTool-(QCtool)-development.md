## Background

Lets change the anonymizeTool so it doesn't use any hard coded path and doesn't depend on other libraries.

Lets consider $ANONYMIZER_ROOT the path where the anonymizeTool is installed.
List of configuration files used by the anonymizeTool

A) .bictranfert

B) profile

C) $ANONYMIZER_ROOT/anonymizeTool (previously qctool)

D) config.java

The software uses many different configuration files and contains hard coded paths.

It starts with a bash file that calls a java process, which in turn calls perl scripts.

More information regarding ID rules and definitions can be found [here](https://github.com/aces/Loris-Trunk/wiki/Loris-ID-rules-and-management).

# Proposed Changes

They have been implemented in the branch named "anonymizeTool" in stgeorgn/Loris-QCTool in Github.
## Change 1- New name: anonymizeTool

All scripts, files and classes using the word "qctool" now use "anonymizeTool".

This changes nothing to the software; just rename and replace all qctool.
## Change 2- File : $ANONYMIZER_ROOT/anonymizeTool (previously qctool)

The goal here is to define all paths at this stage and create system variables that can be used at all stages by the software.

Before changes:

     #!/bin/bash

     TMPDIR=/usr/tmp
     export TMPDIR
     PATH=/usr/local/qctool/scripts:/usr/local/dicomSummary:/usr/local/dcmtk/bin:${PATH}
     export PATH

     /usr/local/java/bin/java -Djava.library.path=/usr/local/qctool/extlibs/swt-M20060921-0945-gtk-linux-x86 -cp /usr/local/qctool/extlibs/mysql-connector-java-5.0.4-bin.jar:/usr/local/qctool/extlib/swt-M20060921-0945-gtk-linux-x86/swt.jar:/usr/local/qctool/bin ca.mcgill.mni.bic.QcTool

After changes:

    #!/bin/bash

    ######################################
    ###       CONFIGURATION PART       ###
    ######################################

    # anonymizeTool location
    ANONYMIZER_ROOT=/data/workstation/anonymizeTool

    # DCMTK source location
    DCMTK_SOURCE=/usr/local/dcmtk/bin

    # dicomSummary source location
    DICOM_SOURCE=/data/workstation/dicomSummary

    #######################################
    ### THIS PART SHOULD NOT BE CHANGED ###
    #######################################

    # Adding these path to the environment variables
    PATH=$ANONYMIZER_ROOT/scripts:$DICOM_SOURCE:$DCMTK_SOURCE:${PATH}
    export PATH

    TMPDIR=/tmp
    export TMPDIR

    # Adding 2 System properties to get rid of hard-coded paths:
    # java.library.path = path to required java libraries (needed by swt)
    # anonymizeToolRoot = path to anonymizeTool (to generate logs)
    # the last part adds class paths and starts the anonymizeTool

    /usr/bin/java  -Djava.library.path=$ANONYMIZER_ROOT/extlibs/jni -DanonymizeToolRoot=$ANONYMIZER_ROOT -cp $ANONYMIZER_ROOT/extlibs/*:$ANONYMIZER_ROOT/bin/ ca.mcgill.mni.bic.AnonymizeTool

## Change 3- Including all libraries needed by the anonymizeTool

The file $ANONYMIZER_ROOT/extlibs/swt.jar depends on libswt-gtk-3555.so and libswt-pi-gtk-3555.so.
Let's add these 2 files to $ANONYMIZER_ROOT/extlibs/jni/.

    NOTE : Unsure which version of swt the Montreal team is using. swt-M20060921-0945-gtk-linux-x86 seems to be missing.

## Change 4- Removing hard-coded paths for logs
### File : AnonymizeTool.java (Previously QcTool.java)

       public static void main(String[] args) {
        PropertyConfigurator.configure("/usr/local/qctool/logconfig.property");

        logger.info("Starting QcTool");
        
        logger.debug("Environment: \n" + System.getenv());
        
        logger.debug("Creating TarchiveDatabase");
        tarDb = new TarchiveDatabase();
        
        logger.debug("Starting main window");
        @SuppressWarnings("unused")
        QcToolMainWindow mainWindow = new QcToolMainWindow(tarDb);
        logger.info("Closing QcTool");
        }

Change to :

       public static void main(String[] args) {
        
        String anonymizeToolRoot = System.getProperty("anonymizeToolRoot");

        if(anonymizeToolRoot != null){
            PropertyConfigurator.configure(anonymizeToolRoot+"/logconfig.property");
        }
        else{
            PropertyConfigurator.configure("/usr/local/anonymizeTool/logconfig.property");
        }

        logger.info("Starting AnonymizeTool");
        
        logger.debug("Environment: \n" + System.getenv());
        
        logger.debug("Creating TarchiveDatabase");
        tarDb = new TarchiveDatabase();
        
        logger.debug("Starting main window");
        @SuppressWarnings("unused")
        AnonymizeToolMainWindow mainWindow = new AnonymizeToolMainWindow(tarDb);
        logger.info("Closing AnonymizeTool");
         }

### File : logconfig.property

    log4j.appender.R.File=/Users/STLIBIS/qctool.log

Change to :

    log4j.appender.R.File=${anonymizeToolRoot}/anonymizeTool.log

## Change 5- Removing hard-coded profile
### File : config.java

Let's add the profile name in this configuration file.

 public String profile = "your_profile_name";

### File : SeriesInfoWidget.java

     String[] command = {"updateHeaders.pl", "-verbose", "-database", "-profile", "ibis", "-series",    Integer.toString(series.seriesNumber),
                "-set", "SeriesDescription", seriesDescriptionField.getText(),
                series.parentStudy.getPath()};

Change to :

     Config config = Config.singleton();
     String[] command = {"updateHeaders.pl", "-verbose", "-database", "-profile", config.profile, "-series", Integer.toString(series.seriesNumber),
                "-set", "SeriesDescription", seriesDescriptionField.getText(),
                series.parentStudy.getPath()};

### File : StudyInfoWidget.java

      String[] command = { "updateHeaders.pl", study.getPath(), "-verbose", "-database", "-profile", "ibis", "-set",
                "PatientsName", patientNameField.getText(), "-set",
                "PatientID", patientIdField.getText(), "-set", "PatientsSex",
                patientSexField.getText(), "-set", "PatientsBirthDate",
                patientDoBField.getText().replaceAll("-", "") };

Change to :

      Config config = Config.singleton();
      String[] command = { "updateHeaders.pl", study.getPath(), "-verbose", "-database", "-profile", config.profile, "-set",
                "PatientsName", patientNameField.getText(), "-set",
                "PatientID", patientIdField.getText(), "-set", "PatientsSex",
                patientSexField.getText(), "-set", "PatientsBirthDate",
                patientDoBField.getText().replaceAll("-", "") };

# Other suggested developments

    * Reduce to only one configuration file

For example the .bictranfer is not needed and could be put in the profile.

BASH script could transfer variables to Java and Java to Perl.

Using an xml file for the java configuration is another option.

    * Remove hard-coded paths to libraries in Perl scripts located in $ANONYMIZER_ROOT/scripts.

These paths are not needed since they are exported in $ANONYMIZER_ROOT/anonymizeTool.

However, while using eclipse these paths need to be defined somewhere.

    * Clean tool code, not all classes, files and scripts are needed
