#### *New -- at bottom* : Extracting list of locked tables from REDCap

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
Once tables are locked in REDCap, their data is ready for export and then import into LORIS.<br>
Here's how to generate a list of which tables in REDCap are already locked. 

#### From "Public" NDN REDCap on cric.med.alberta.ca 
1. Get cookies : <BR>
curl --dump-header REDCap_Alberta_header.txt --data "username=MyUsername&password=MyPassword&redcap_login_a38us_09i85=&submitted=1" https://cric.med.ualberta.ca/neurodevnet/index.php

2. Get csv table of locked/unlocked records  &nbsp; e.g. for Project id 30 : FASD_copy <BR>
curl --cookie REDCap_Alberta_header.txt "https://cric.med.ualberta.ca/neurodevnet/redcap_v4.3.3/Locking/esign_locking_management.php?pid=30&csv" >REDCap_Alberta_FASD-copy_Locking_read.csv

3. Parse & filter the output file into a list of only the table names registered as Locked.  <BR>
e.g for FASD-copy : Demographics (there's just one locked table) <BR>
If awk and sed tools are available (and commas are never used in record & form names), use :  <BR>
cat REDCap_Alberta_FASD-copy_Locking_read.csv | sed '1d' | awk -F, '{if ($3 != "") print $2}' > REDCap_FASD-copy_Locked_Tables.dat

Note: The cric/Alberta server requires submitted=1, probably due to different versions of REDCap installed here.   <BR>
chibi at UBC, however, has a second layer of security (the neurodevnet group login) 

#### From "Sandbox" REDCap on chibi/UBC 
1. Get cookies  <BR>
curl --user NDNUsername:NDNPassword --dump-header REDCap_chibi_header.txt --data "username=MyUsername&password=MyPassword&redcap_login_a38us_09i85=" http://nd-vs-05.chibi.ubc.ca/list/redcap/index.php

2. Get csv table of locked/unlocked records  &nbsp; e.g. for Project id 2 : Example Database (Longitudinal) <BR>
curl --user NDNUsername:NDNPassword  --cookie REDCap_chibi_header.txt "http://nd-vs-05.chibi.ubc.ca/list/redcap/redcap_v4.2.1/Locking/esign_locking_management.php?pid=2&csv" >REDCap_chibi_Locking_read.csv

3. Extracting list of locked tables : see # 3 above. 
