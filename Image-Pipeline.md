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

