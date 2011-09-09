#### *New -- at bottom* : Extracting list of locked tables from REDCap

### REDCap :: LORIS terminology
Table  == One Record of one subject's data on one instrument, at one timepoint (visit)<br>
Record == PSCID (unique subject/participant id)<br>
Form   == Instrument (E.g. Demographics)<br>
Event  == Visit / timepoint <br>

N.B.: FASD-REDCap / the FASD project assumes that no single candidate will have 2 data records for the same instrument.  (On other longitudinal LORIS projects (IBIS, GUSTO...) it is common to administer an instrument to a candidate multiple times, namely on separate visits.) 

### Building the form
![form](https://github.com/stgeorgn/Loris-Trunk/blob/master/docs/wikiImages/1.jpg?raw=true)
### Populating the form with data
![form](https://github.com/stgeorgn/Loris-Trunk/blob/master/docs/wikiImages/2.jpg?raw=true)

### Database schema
![form](https://github.com/stgeorgn/Loris-Trunk/blob/master/docs/wikiImages/3.jpg?raw=true)

### Table flag
![form](https://github.com/stgeorgn/Loris-Trunk/blob/master/docs/wikiImages/flag.png?raw=true)

Data entry must be complete
Administration : None, Partial, All  (we can choose what we want)
validity : If you doubt the data you can use that field

### Extracting List of Locked Tables from REDCap : 
Once a given participant's instrument data is finalized and locked, the data is ready for export and then import into LORIS.<br> 

Side note on terminology [ please also see Terminology at the top of this page ]  
In REDCap, one participant's instrument data is known  as a "table".  <BR>
In LORIS it would be called a single record in a table, specifically: a candidate-visit (timepoint) record in a given instrument table.  
<br>
Here's how to generate a list of which candidate-visit-instrument records or "tables" in REDCap are already locked. 
<br>
#### From "Public" NDN REDCap on cric.med.alberta.ca 
1. Get cookies : <BR>
curl --dump-header REDCap_Alberta_header.txt --data "username=MyUsername&password=MyPassword&redcap_login_a38us_09i85=&submitted=1" https://cric.med.ualberta.ca/neurodevnet/index.php

2. Get csv table of locked/unlocked records  &nbsp; e.g. for Project id 30 : FASD_copy <BR>
curl --cookie REDCap_Alberta_header.txt "https://cric.med.ualberta.ca/neurodevnet/redcap_v4.3.3/Locking/esign_locking_management.php?pid=30&csv" >REDCap_Alberta_FASD-copy_Locking_read.csv

3. Parse and filter the output file into a csv file of candidate && instrument pairs for which the data record is Locked.<br>
If awk is available, use :  <BR>
cat REDCap_Alberta_FASD-copy_Locking_read.csv | awk -F, '{if ($3 && NR>1) print $1","$2}'  > REDCap_FASD-copy_Locked_Records.csv
e.g for FASD-copy : "test,Demographics" (there's just one locked record) <BR>
Note: output file will be in .csv format, consisting of "candidate,instrument" pairs <BR>

Note: The cric/Alberta server may require submitted=1, likely due to different versions of REDCap installed here.

Note from Elodie: I do not require submitted=1 to get the cookies from the index page. It might be a setting specific to the MNI server.   <BR>
chibi at UBC, however, has a second layer of security (the neurodevnet group login) 

#### From "Sandbox" REDCap on chibi/UBC 
1. Get cookies  <BR>
curl --user NDNUsername:NDNPassword --dump-header REDCap_chibi_header.txt --data "username=MyUsername&password=MyPassword&redcap_login_a38us_09i85=" http://nd-vs-05.chibi.ubc.ca/list/redcap/index.php

2. Get csv table of locked/unlocked records  &nbsp; e.g. for Project id 2 : Example Database (Longitudinal) <BR>
curl --user NDNUsername:NDNPassword  --cookie REDCap_chibi_header.txt "http://nd-vs-05.chibi.ubc.ca/list/redcap/redcap_v4.2.1/Locking/esign_locking_management.php?pid=2&csv" >REDCap_chibi_Locking_read.csv

3. Extracting list of locked tables : see # 3 above. 
