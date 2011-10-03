How to create an instrument from scratch.

## A. Detailed instructions
### 1. The instrument file
Use the blank instrument template found at lorisdb/docs/instruments/NDB_BVL_Instrument_TEMPLATE.class.inc

Name the file NDB_BVL_Instrument_<TEST_NAME>.class.inc where <TEST_NAME> is the name of the instrument, in lower case.

Likewise, the class name should be NDB_BVL_Instrument_<TEST_NAME>.class.inc and should be placed in lorisdb/project/instruments/

To activate XIN rules, include this line in the main() : 
        $this->form->addFormRule(array(&$this,'XINValidate'));


### 2. Add Questions to the Quickform.

replace all instances of <TEST_NAME> in the template.

replace <INSTRUMENT TITLE> with the full name of the instrument, mixed case, as it is to be displayed on the web form.

in functions _page[1-9], place QuickForm elements, as needed.  See QuickForm documentation for allowable element types.

There are some wrappers created, for convenience, in the NDB_BVL_Instrument.class.inc base class (such as addTextElement, addTextAreaElement and addYesNoElement).

Modify the _requiredElements array containing <FIRST QUESTION OF EACH PAGE> to include 'Examiner' and the first question of each page (ie. $this->_requiredElements = array('Examiner', 'q_1', 'q_19', 'q_37', 'q_55');

A few gotchas regarding particular cases...

add any date elements used to the dateTimeFields array (so that they will be converted between HTML_Quickform and MySQL formats automagically).

add any multiple select elements to the _selectMultipleElements array.  This way they will be tranfered between the database and the QuickForm smoothly.

Quickform element names should not end in "_status".  This word is reserved for the names of select boxes accompanying text fields and causes particular (peculiar?) functionality.

Brief note on XIN rules, which are sometimes used instead of wrappers to execute constraints on fields: 

1. How to make a field within a group (i.e. a field + field_status pair) optional : 
$this->XINRegisterRule("WASI_performance_iq_standard", array("WASI_performance_iq_standard{@}=={@}NEVER_REQUIRED"), "",  "WASI_performance_iq_standard_group");

2. How to make a field within a group mandatory, i.e. force fill if its _status field is empty
$this->XINRegisterRule("WASI_full_scale_iq_standard", array("WASI_full_scale_iq_standard_status{@}=={@}"), "This field is mandatory.", "WASI_full_scale_iq_standard_group");

### 3. To view this instrument, insert the necessary records into database
Insert a record into the table "test_names" where Test_name = <TEST_NAME> and Full_name is a full text title, LimitAge=0 (worthless field), Sub_group is = the appropriate id from the test_subgroups table.

For example:
INSERT INTO test_names VALUES ('', 'saliva_36', 'Saliva 36 Months', '0', '1', NULL);

If Not Paged (if the instrument is very short and all questions appear on a single page)
* remove the switch in the _setupForm method 
* all elements should be added directly in the main method (i.e. the createElement() statements).	

Do not execute any sql statements to insert into instrument_subtests. 
... or maybe ?  insert just one page
insert into instrument_subtests VALUES('', 'vineland_abridged', 'vineland_abridged', 'Vineland (abridged)', 1);


If Paged... 	

Insert one record per page into the table "instrument_subtests" where Subtest_name is the page name (case for $this->page in the instrument)

Format of the instrument_subtests table:
	 	
| ID | Test_name    | Subtest_name       | Description | Order_number |
|  1 | bayley_behav | bayley_behav_page1 | Items 1-30  |            1 |
Example SQL statement:

-INSERT INTO instrument_subtests(ID, Test_name, Subtest_name, Description, Order_number) VALUES('', 'saliva_36', 'saliva_36_page1', 'Page 1', 1);

INSERT INTO instrument_subtests(ID, Test_name, Subtest_name, Description, Order_number) VALUES('', 'saliva_36', 'saliva_36_page2', 'Page 2', 2);

### 4. Assign the instrument to a test battery

Insert a record into the table "test_battery" where AgeMinDays is the minimum age, in days, of the subject so as to be assigned this test and AgeMaxDays is the maximum age.  Active = Y, Stage (for MAVAN) = 'Visit', SubprojectID.

Leeway of 45 days on either side of the timepoint is usually allowed as cushioning, but depends on the need of the project.

For example:

INSERT INTO test_battery VALUES ('', 'irle', '-140', '-70', 'Y', 'Visit', '1', NULL);

### 5. Create the instrument database table

from the /lorisdb/tools directory...

run the command:  find ../project/instruments/NDB_BVL_Instrument_<TEST_NAME>.class.inc | php 

quickform_parser.php

For example:

find ../project/instruments/NDB_BVL_Instrument_irle.class.inc | php quickform_parser.php

this will create the temporary file "ip_output.txt"

run the command:   php generate_tables_sql.php

This will create an sql CREATE TABLE file in the tools/tables_sql directory for each instrument in the 

ip_output.txt staging file.  It will be named <INSTRUMENT_NAME>.sql.

Run (source) this file in mysql (or copy paste it in).

source tables_sql/wasi.sql

If you want this instrument to apply to pre-existing candidates at pre-existing visits/timepoint, you should also run : 

php assign_missing_instrument.php

This will identify which (new) instruments should be populated into which (existing) candidate timepoints. 
To actually populate these timepoints with the select instruments, run : 

php assign_missing_instrument.php confirm 

[ For populating certain candidates/timepoints/instruments but not others, ask for help]

### 6. Assign a candidate the instrument

To test the instrument in the development environment, create the appropriate timepoint for a candidate.

Start the visit stage, ensuring that the visit date falls within the range specified in the test_battery table.

Play with the instrument to test it.

It might be helpful to turn <showDatabaseQueries> on (set to 1) in the config.xml file, for debugging.

### 7. Add a category to Mantis bug tracker for this instrument.

-- Example SQL inserts

-- Monteral Prenatal FULL TEXT Instrument

INSERT INTO test_names VALUES ('', 'montreal_prenatalFULLTEXT', 'Montreal Prenatal FULL TEXT', '0', '1');

INSERT INTO instrument_subtests VALUES('', 'montreal_prenatalFULLTEXT', 'montreal_prenatal_page1', 'Page 1', 1);

INSERT INTO instrument_subtests VALUES('', 'montreal_prenatalFULLTEXT', 'montreal_prenatal_page2', 'Page 2', 2);

INSERT INTO instrument_subtests VALUES('', 'montreal_prenatalFULLTEXT', 'montreal_prenatal_page3', 'Page 3', 3);

INSERT INTO instrument_subtests VALUES('', 'montreal_prenatalFULLTEXT', 'montreal_prenatal_page4', 'Page 4', 4);

INSERT INTO instrument_subtests VALUES('', 'montreal_prenatalFULLTEXT', 'montreal_prenatal_page5', 'Page 5', 5);

INSERT INTO instrument_subtests VALUES('', 'montreal_prenatalFULLTEXT', 'montreal_prenatal_page6', 'Page 6', 6);

INSERT INTO instrument_subtests VALUES('', 'montreal_prenatalFULLTEXT', 'montreal_prenatal_page7', 'Page 7', 7);

INSERT INTO instrument_subtests VALUES('', 'montreal_prenatalFULLTEXT', 'montreal_prenatal_page8', 'Page 8', 8);

INSERT INTO instrument_subtests VALUES('', 'montreal_prenatalFULLTEXT', 'montreal_prenatal_page9', 'Page 9', 9);

INSERT INTO instrument_subtests VALUES('', 'montreal_prenatalFULLTEXT', 'montreal_prenatalFULLTEXT_all', 'Whole questionnaire', 10);

INSERT INTO test_battery VALUES ('', 'montreal_prenatalFULLTEXT', '1050', '1140', 'Y', 'Visit', '3');

## B. Summarized instructions

1 - (step 3 above)

INSERT INTO test_names VALUES ('', INSTRUMENT_NAME, DESCRIPTION, '0', '1', NULL);

INSERT INTO test_names VALUES ('', 'demographic', 'demographic data', '0', '1', NULL);

2 - (step 3 above)

if you have page inserts, for each page do:

INSERT INTO instrument_subtests VALUES('', INSTRUMENT_NAME, PAGE_NAME, 'Page 1', 1);

INSERT INTO instrument_subtests VALUES('', 'demographic', 'demographic_page1', 'Page 1', 1);

3 - (step 4 above)

INSERT INTO test_battery VALUES ('', INSTRUMENT_NAME, AGEMINDAYS, AGEMAXDAYS, 'Y', 'Visit', '1', NULL);

INSERT INTO test_battery VALUES ('', 'demographic', '0', '0', 'Y', 'Visit', '1', NULL);

4 - (step 5 above)

cd /var/www/neurodb/tools/

find ../project/instruments/NDB_BVL_Instrument_<TEST_NAME>.class.inc | php quickform_parser.php

find ../project/instruments/NDB_BVL_Instrument_demographic.class.inc | php quickform_parser.php

5- (step 5 above)

php generate_tables_sql.php

cd tables_sql

sql file named same as instrument name should be there (demographic.sql)


