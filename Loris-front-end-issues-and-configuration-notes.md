This page contains tips and tricks and reminders about configuring both the front end and back end of a LORIS installation. 

### Site 1 not viewable in Statistics:  Test site or Real site?
A common practice in past LORIS Projects (e.g. IBIS) has been to use site # 1 a test site, for dummy subjects and dummy data.
If this is not the case in your project, you should remove the restrictions in the back-end that prevent site 1 from supplying data to, say , the Statistics module.  

Look for conditions in projects/libraries/NDB_Menu_Statistics_Class.inc such as : <br>
~line 146: WHERE CenterID IN (2, 3, 4, 5)", $centers);   <br>
~line 235: Make sure $sites array includes site # 1<br>
~lines 202, 220, 546, 583 and 584, 585  : various .CenterID <> 1 restrictions <br>

### User permissions
First, make sure the role data_entry appears in the permissions table and the config.xml file. 

Only permissions that you have are visible/manipulable by you, in the interface.
Therefore in the back end, you must give yourself data_entry permission (for example), before you can grant it to another user.  Once you grant it to yourself in the back end, this permission should become
visible to you in the front end User Accounts tab, and thereby assignable to other users by you there.  
It's also best to grant permissions using the front end, because it can get messy in the back end, requiring changes in multiple tables. 

