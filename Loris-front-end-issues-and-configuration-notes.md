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

Table of permissions (from IBIS project)<br>
|      1 | superuser                      | There can be only one Highlander<br>
|      2 | user_accounts                  | User management<br>
|      3 | user_accounts_multisite        | Across all sites create and edit users<br>
|      4 | context_help                   | Edit help documentation<br>
|      5 | bvl_feedback                   | Behavioural QC<br>
|      6 | mri_feedback                   | Edit MRI feedback threads<br>
|      8 | send_to_dcc                    | Send to DCC<br>
|      9 | unsend_to_dcc                  | Reverse Send from DCC<br>
|     10 | access_all_profiles            | Across all sites access candidate profiles<br>
|     11 | data_entry                     | Data entry<br>
|     12 | certification                  | Certify examiners<br>
|     13 | certification_multisite        | Across all sites certify examiners<br>
|     14 | timepoint_flag                 | Edit exclusion flags<br>
|     15 | timepoint_flag_evaluate        | Evaluate overall exclusionary criteria for the timepoint<br>
|     16 | mri_safety                     | Review MRI safety form for accidental findings<br>
|     17 | reliability_edit_all           | Access all reliability<br>
|     18 | video_upload                   | Access the videos<br>
|     19 | edit_final_radiological_review | Can edit final radiological reviews<br>
|     20 | view_final_radiological_review | Can see final radiological reviews<br>
|     21 | reliability_swap_candidates    | Can swap reliability candidates<br>
|     24 | blind_swap_candidates          | Swap Blind Coding Candidates<br>
|     25 | blind_add_candidates           | Add Blind Coding Candidates<br>
