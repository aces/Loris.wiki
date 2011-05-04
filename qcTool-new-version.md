Lets change the qctool so it doesn't use any hardcoded path and doesn't depends on other libraries.

CONFIGUATION FILES USED

A) .bictranfert
B) profile
C) $qctool_root
D) config.java





1- File : $qctool_root/qctool

#!/bin/bash



Change to

`#!/bin/bash`

`######################################`

`###       CONFIGURATION PART       ###`

`######################################`

`# where is the QCTOOL installed`

`QCTOOL_ROOT=/home/nicolas/workspace/qctool`

`# where is your DCMTK source`

`DCMTK_SOURCE=/usr/local/dcmtk/bin`

`# where is your DicomToolKit source`

`DICOM_SOURCE=/data/workstation/dicomSummary`

`######################################`

`### THIS PART SHOULD NOT BE CHANGE ###`

`######################################`

`#library that will be needed by perl`

`PATH=$QCTOOL_ROOT/scripts:$DICOM_SOURCE:$DCMTK_SOURCE:${PATH}`

`export PATH`

`TMPDIR=/tmp`

`export TMPDIR`

`# Adding 2 System properties, `

`# java.library.path is needed by the swt to find 2 files it needs`

`# qcToolRoot will be used by the log configurator to make it dynamic`

`# the last part reference the needed classpaths and start the qctool`

`/usr/bin/java  -Djava.library.path=$QCTOOL_ROOT/extlibs/jni -DqcToolRoot=$QCTOOL_ROOT -cp $QCTOOL_ROOT/extlibs/*:$QCTOOL_ROOT/bin/ ca.mcgill.mni.bic.QcTool`

 





TO DO

take off all qctool (change name)
( make more simple configuration file (should be 1 file)
problem with perl