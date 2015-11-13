**[[HOME|Home]]** > **[[SETUP|Setup]]** > **[[BEHAVIOURAL DATABASE|Behavioural Database]]**

***

1. [Instrument Builder](#instrument-builder)
2. [Scoring algorithms](#scoring-algorithms)
3. [Populate test_battery table](#populate-test_battery-table)
4. [Populate Examiners table](#populate-examiners-table)
5. [Testing the Instrument in web form](#testing-the-instrument-in-web-form)
6. [Excluding Instruments](#excluding-instruments)
7. [Instrument Permissions](#instrument-permissions)
8. [Instrument Manager](#instrument-manager)


***

The Behavioural Database is the part of LORIS that implements the battery of tests and questionnaires which are administered and used to collect data on participants in a given study.  

These behavioural, psychological, and clinical tests are known as 'instruments'.  The 'battery' is a list of which instruments are to be administered on each cohort of participants, and typically varies per timepoint and per study site.  For example, the battery of instruments administered at a participant's first visit (e.g. timepoint V01) may depend on which cohort and study site they belong to.  A participant may be tested on a certain set of instruments if they are in cohort A and from site X, but would be tested on different instruments if they are registered in cohort B at site Y. 

Instrument forms fall into three categories: basic forms, forms with scoring algorithms, and uploaded data.

For complex forms requiring rules and logical dependencies between fields, please follow the [[Instrument Coding Guide|Instrument Coding Guide]].

If you are attempting to install an instrument already coded in PHP, please see the [[Instrument Coding Guide|Instrument-Coding-Guide#generate-the-mysql-table]].  Examples include the MRI Parameter Form and Radiological Review.

1. ### Instrument Builder

    The Instrument Builder enables admin-level users to create simple Instrument forms through the LORIS front-end. This module is listed under the Admin menu. (For complex forms please follow the [[Instrument Coding Guide|Instrument Coding Guide]].)

   1. Create Instrument form (*.linst file)

      To start a new form, click Create Instrument. To upload and resume work on a previously created form, click Load Instrument (optional). For each field, select a type, provide the Question Name (e.g. handedness_q01_writing), Question Text (e.g Which hand is used for writing?), and other elements as required. Usable data types include:

      Field Type | Description
      --- | ---
      Header | Specifies page title or section header. Text appears boldface at page centre. Note: Instrument Name automatically becomes the header at the top of form.
      Label | Functions as a subtitle to introduce a subset of questions
      Score Field | Specifies data entry fields. Scored field type must be indicated in "data entry" section.
      Textbox | Used for fields with free text, preferably short answers
      Textarea | Used for free text fields with longer inputs such as general comments, etc.
      Dropdown | 'Dropdown option' row appears where option set entered. Once completed, click 'add row'. To create new dropdown menu, click 'reset'. 'not_answered' automatically added
      Multiselect | Used for fields that have a select box where multiple options can be chosen.
      Date | Used for creating a date field such as Date of Birth. Note: Date of Administration is automatically added at the top of form. 
      Numeric | Used for creating a numeric field such as Height, Weight, etc.
      Blank Line | "Question Name" and "Question Text" can be left blank to separate page sections.
      Page Break | Used to add a new page. "Question Text" can be the name of the new page.

      > Do not use apostrophes (') or quotation marks in any field.

      > **Instrument Name**, **Date of Administration**, and **Age at administration** will be added automatically at the top of the instrument form.

      > **Question Name** must be unique, brief (shorter than 64 characters) and lowercase with no spaces (e.g. primary_language); this value becomes the MySQL field name in the instrument table (Database Name (DB). Question names should not end in "_status", as this is reserved for select boxes accompanying text fields.

      > **Question Text** describes the item for data entry purposes, and often reflects the source questionnaire directly (e.g. "What is the child’s primary language?")

      > Click the Add Row button once all field information has been completed. In the preview panel underneath, click to edit any Question Name (in column Database Name (DB)). Click on Save Instrument and Validate, then Save to complete your instrument and download the $TESTNAME.linst file to your computer.

   2. Create and add Instrument tables to database

      > Note: scripts may generate PHP Notice messages, which is normal and should not affect output.

      Copy the downloaded $TESTNAME.linst file from your local machine into loris/project/instruments/ on the LORIS server, and the file is apache-readable (e.g. chmod a+r). Then generate its MySQL table schema file ($TESTNAME.sql or $TESTNAME.super_sql) by running the following php script:

      ```bash
      cd /var/www/$projectname/tools
      cat ../project/instruments/$TESTNAME.linst | php generate_tables_sql_and_testNames.php
      ```

      In MySQL, source the *.sql (or *.super_sql) file that was generated above:  

      ```bash
      > source ../project/tables_sql/$TESTNAME.sql
      ```

      > NOTE: Instrument files (*.linst, *sql) should be committed to a project-specific git repository.

   3. Updating or modifying Instruments - Caveat

      In case of any changes to instrument field types, number of fields (add or delete), or field names, repeat step 1.i and 1.ii, keeping a safe copy of the original *.sql file, then substituting generate_tables_sql.php as the php script run in step (ii). NB: sourcing the *.sql file output by this script will delete all previously entered data for this instrument. To avoid losing data, instead diff the original *.sql file against the new file, and use mysql "alter table" statements to implement the specific instrument field changes.

2. ### Scoring algorithms

   Filename must be in Instrument_name.score format. It can be coded in any scripting language but we suggest using our PHP example. CommentID is passed as the first argument, after which it selects from Instrument_table, performs calculations and updates using the CommentID. Below is a sample scoring script for BMI calculation:

   ```php
#!/usr/bin/php
<?php
/* Test_name Scoring
* Description of the scoring algorithm
* @category Instrument
* @package  Test_name
* @author   Author
* @license  Loris License */
require_once "../tools/generic_includes.php";
require_once "Database.class.inc";
$CommentID = $argv[1];
$db =& Database::singleton();
if (Utility::isErrorX($db)) {
            print "Could not connect to database: " . $db->getMessage();
                        exit(1); }
$query = "SELECT * from 'test_name' WHERE CommentID = :CommentID";
$WhereCriteria = array('CommentID'=>$CommentID);
$result        = $db->pselectRow($query, $WhereCriteria);
if (Utility::isErrorX($result)) {
            print "Query has failed to select: ".$result->getMessage();
                        exit(2); }
$scores = array();

//check unit of measurement
if ($result['unit_of_measurement'] == 'standard') {
    $query_std = "SELECT bmi_value FROM bmi_standard WHERE height_feet =:hgt_feet AND height_inches=:hgt_inches AND weight=:wgt_pounds";
    $Where     =  array('hgt_feet'=>$result['height_feet'], 'hgt_inches'=>$result['height_inches'],
'wgt_pounds'=>$result['weight_pound']);
  
$scores['bmi_value'] = $db->pselectOne($query_std, $Where);   

} else if ($result['unit_of_measurement'] == metric) {$query_metric = "SELECT bmi_value FROM bmi_metric WHERE height_cms=:hgt_cms'' AND weight_kgs=:wgt_kgs";
$Where = array('hgt_cms'=>$result['height_cms'], 'hgt_kgs'=>$result['weight_kgs']);
 $scores['bmi_value'] = $db->pselectOne($query_metric, $Where);}

if ($bmi_value <= 18.5) { $scores['bmi_category'] = 'Underweight';} 
else if ($bmi_value > 18.5 && $bmi_value <= 24.9 ) {$scores['bmi_category'] = 'Normal weight';} 
else if ($bmi_value >= 25 && $bmi_value <= 29.9) {$scores['bmi_category’] = 'Overweight';} 
else if ($bmi_value >= 30) {$scores['bmi_category'] = 'Obesity';}

//save scores
$result = $db->update('test_name', $scores, $WhereCriteria);
if ($db->isError($result)) {
    print "Could not save total score: ". $result->getMessage();
    exit(3);}
exit(0);
?>
   ```

3. ### Populate test_battery table

   Insert a record to add the instrument to the test battery for any given cohort, study site, and/or visit:

   ```
   INSERT INTO test_battery (Test_name, AgeMinDays, AgeMaxDays, Active, Stage, SubprojectID, Visit_label, CenterID, firstVisit) VALUES ('$test', '1', '99999', 'Y', 'Visit', '1', 'V1', NULL,NULL);
   ```

   > **Note:** CenterID and VisitLabel can be unspecified (NULL) e.g. CenterID = NULL if test is administered across all sites.  However, each instrument must have (minimum) one entry per Subproject/cohort. Specify firstVisit='Y' if a particular instrument should always be part of all candidates' first registered visit. Specify firstVisit='N' if a particular instrument should never be part of any candidate's first registered visit. By default, firstVisit is NULL.
   
   > **Caveat on required metadata for instruments:** All instruments must appear in the test_names and test_subgroups tables. Test Subgroups are used to group/categorize instruments within a timepoint's list of instruments. For all *.linst instruments created via the Instrument Builder, running the php script in Section B1.ii takes care of this step. Consult the Loris Instrument Coding Guide for multi-page instruments requiring entries in the instrument_subtests table, or complex instruments that require manual coding.

4. ### Populate Examiners table

   Populate examiners table with all personnel likely to administer any questionnaires/tests for each study site. This is a pre-requisite to beginning instrument data entry, as data forms will not save without selecting an examiner.

5. ### Testing the Instrument in web form

   Register a DCC candidate, create timepoint, start visit stage (date must be within test_battery-defined age range), then enter sample data, test each field's type and logic constraints. 

   For sandbox debugging purposes, ensure the following section appears in config.xml, and toggle <showDatabaseQueries> to show (1) or hide (0) MySQL queries in the browser.  Never advised in production.

   ```xml
   <gui>
       <showDatabaseQueries>0</showDatabaseQueries>
   </gui>
   ```

6. ### Excluding Instruments

   To exclude instruments from the Data Dictionary and Data Query Tool, go to the Configuration module under the "Study" section under "Excluded instruments" and add/select a valid Test Name (e.g. MRI Parameter Form).

7. ### Instrument Permissions

   Access to specific instruments can be controlled by custom permissions, via the back-end file _project/config.xml_

   ```xml
   <instrumentPermissions>
        <!-- By default (false) anyone has permission -->
        <useInstrumentPermissions>false</useInstrumentPermissions>

        <!-- Add one <instrument> tag for each instrument that is
             having its permissions configured. If an instrument
             is missing, the default is for users to have access -->
        <instrument>
            <!-- Instrument name -->
            <Test_name>sampleInstrument</Test_name>
            <!-- Permission required for accessing the instrument.
                 If multiple permissions are added, *any* of them individually 
                 will allow access to the instrument -->
            <permission>sampleInstrumentPermissionName</permission>
        </instrument>
        <instrument>
            <Test_name>sampleInstrument2</Test_name>
            <permission>sampleInstrument2PermissionName</permission>
        </instrument>
    </instrumentPermissions>
   ```

8. ### Instrument Manager

The Instrument Manager module is designed allow the Loris database Admin superuser to upload and install instrument forms (*.linst files), and to monitor instrument status in LORIS.  

To enable upload and installation of *.linst instrument files created using the Instrument Builder: 

i. Create a separate MySQL user account with CREATE_TABLE as well as Select,Insert,Update and Delete privileges on the database.  This credential should be stored in _project/config.xml_ within the <database> tag section as _quatUser_ and _quatPassword_ : 
   ```xml
   <database>
        ...
        <quatUser>%USERNAME%</quatUser>
        <quatPassword>%PASSWORD%</quatPassword>
        ...
    </database>
   ```

ii.  Ensure that both project/instruments/ and project/tables_sql/ directories are writable by Apache

iii.  If your database name is not 'loris', replace 3 instances where the _dbname_ variable is hardcoded as 'loris' in the [[module's php code|https://raw.githubusercontent.com/aces/Loris/master/modules/instrument_manager/php/NDB_Menu_Filter_instrument_manager.class.inc]]

**[[NEXT: (4) Imaging Database|Imaging-Database]]**