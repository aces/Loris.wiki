This page contains any notes on installation, configuration, and other information concerning the Data Query GUI (henceforth DQG), which is the LORIS module that permits users to query, filter and export (to .csv) specific data fields across multiple database tables.  In particular, it is extremely useful for comparing select data across multiple instruments. 

Text contributed by Dave MacFarlane.

# Derived Variables - for MRI data

Each Loris installation tends to have its own set of derived
variables. A derived variable is a data field which is not directly stored in
the Loris database tables, but is useful for end-user queries from the DQG, and is therefore calculated in the indexed data used by the DQG module.  

Additionally, the IBIS project generates derived variables that take the MRI scanner serial number and
derive the site that the subject was scanned at (and if they used the research or hospital scanner, since we know the scanner serial number from each location.)

Derived variables could theoretically be calculated for anything useful to the DQG not already stored in LORIS.  
At a minimum, it is desirable to have two derived variables per session (visit) to designate the T1 scan and T2 scan which passed visual Quality Control.  These two derived variables are used to ensure that only 1 scan per session and per modality is inserted into the (derived) DQG columns.

It is important to note that derived variables are stored in the parameter_session table. 
The quat scripts (which also populate the DQG with behavioural data) will find and populated data from this table based on the SessionID. 

In order to generate each derived variable, each Loris project typically has a script that will:
1. Get the ParameterTypeID from the parameter_type table for that variable
2. Delete from parameter_session WHERE ParameterTypeID=the above (to clear old, outdated values)
3. Re-insert into parameter_session all data for each session 
This is performed before the quat script is run.

Example (simplified from IBIS script) - derive variable named MRI_Native_T1_File :
$t1_ptid = $db->pselectOne("SELECT ParameterTypeID FROM parameter_type WHERE Name=:parametertype", array('parametertype' => 'MRI_Native_T1_File'));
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


