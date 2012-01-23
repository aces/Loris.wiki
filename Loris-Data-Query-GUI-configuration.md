This page contains any notes on installation, configuration, and other information concerning the Data Query GUI (henceforth DQG), which is the LORIS module that permits users to query, filter and export (to .csv) specific data fields across multiple database tables.  In particular, the DQG is extremely useful for comparing select data across multiple instruments. 

# Derived Variables - for MRI data
(From text by Dave MacFarlane)
A derived variable is a data field which is not directly stored in the Loris database tables, but is useful for end-user queries from the DQG, and is therefore calculated in the indexed data (quat tables) used by the DQG module.  

Each Loris installation typically has its own customized set of derived variables.  For example, the IBIS project derives a site-id variable from the MRI scanner serial number, to determine whether the scan was performed on the research or hospital scanner.

Derived variables could theoretically be calculated for anything useful to the DQG not already stored in LORIS.  
At a minimum, it is desirable to have two derived variables per session (visit) to designate the T1 scan and T2 scan which passed visual Quality Control.  These two derived variables are used to ensure that only 1 scan per session and per modality is inserted into the (derived) DQG columns.

It is important to note that derived variables are stored in the parameter_session table. 
The quat scripts (which also populate the DQG with behavioural data) will find and populated data from this table based on the SessionID. 

In order to generate each derived variable, each Loris project typically has a script that will:

1. Get the ParameterTypeID from the parameter_type table for that variable

2. Delete from parameter_session WHERE ParameterTypeID=the above (to clear old, outdated values)

3. Re-insert into parameter_session all data for each session 

This is performed before the quat script is run.

Example (simplified from IBIS script) - deriving variable named MRI_Native_T1_File :

    $t1_ptid = $db->pselectOne("SELECT ParameterTypeID FROM parameter_type WHERE Name=:parametertype", 
           array('parametertype' => 'MRI_Native_T1_File'));
    $db->delete('parameter_session', array('ParameterTypeID'=>$t1_ptid);

    /* This gets every selected scan. Only 1 scan per session should be selected */
    $sessions = $db->pselect("SELECT f.SessionID, f.File, f.QCStatus FROM files f
           JOIN parameter_file pf USING(FileID)
           JOIN parameter_type pt USING(ParameterTypeID)
                   WHERE File like '%t1w%'
                       AND pt.Name='Selected' AND COALESCE(pf.Value, '') <> '' 
                       AND File NOT LIKE '%phantom%'", array());

    foreach($sessions as $row) {
           $val = array();
           print "Inserting $row[SessionID]\n";
           $val['SessionID']=$row['SessionID'];
           $val['Value'] = $row['File'];
           $val['ParameterTypeID'] = $t1_ptid;
           $val['InsertTime'] = time();
           $db->insert("parameter_session", $val);
    }



# How to Populate the parameter_type table 
Derived variables (for MRI) should be inserted into the parameter_type table in LORIS.

Fields & values to populate -- based on ASD table structure (11 fields):

    mysql> desc parameter_type;
    +-----------------+------------------+------+-----+---------+----------------+
     | Field           | Type             | Null | Key | Default | Extra          |
     +-----------------+------------------+------+-----+---------+----------------+
     | ParameterTypeID | int(10) unsigned | NO   | PRI | NULL    | auto_increment |
     | Name            | varchar(255)     | NO   | MUL |         |                |
     | Type            | varchar(1024)    | YES  |     | NULL    |                |
     | Description     | text             | YES  |     | NULL    |                |
     | RangeMin        | double           | YES  |     | NULL    |                |
     | RangeMax        | double           | YES  |     | NULL    |                |
     | SourceField     | text             | YES  |     | NULL    |                |
     | SourceFrom      | text             | YES  |     | NULL    |                |
     | CurrentGUITable | varchar(255)     | YES  |     | NULL    |                |
     | Queryable       | tinyint(1)       | YES  |     | 1       |                |
     | SourceCondition | varchar(255)     | YES  |     | NULL    |                |
     +-----------------+------------------+------+-----+---------+----------------+
     11 rows in set (0.03 sec)


Populate as follows: [ignoring ParameterTypeID field]

    (1) Name: the field name, as it should appear in the DQG
    (2) Type - database type e.g. varchar 255
    (3) Description - long-form description of the field
    (4) RangeMin - NULL  (ignore: these aren't really used)
    (5) RangeMax - NULL
    (6) SourceField - for a derived variable, this is usually empty
    (7) SourceFrom = "parameter_session"
    (8) CurrentGUITable - auto populated by quat script
    (9) Queryable = true
    (10) SourceCondition - ignore

There's one last field used in IBIS : "isFile" -- may not be currently applicable to other projects, but is a worthwhile addition in anticipation of upcoming features.
Indicates whether the field there is a ptr to a file, or some other data [true/false]

This is because the parameter_type table is, in fact, a data dictionary for the quat table.

So the binary field isFile was used in IBIS to flag whether this quat
table field is expected to hold data (normal field, like a numerical
value or date or text field) or a pointer to a file.
isFile is true for T1 and T2, because there are scans (files)
associated with these fields.  Leave it false for everything else.
