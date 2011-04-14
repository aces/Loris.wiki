How to create an instrument from scratch.

### 1. The instrument file
Use the blank instrument template found at lorisdb/docs/instruments/NDB_BVL_Instrument_TEMPLATE.class.inc

Name the file NDB_BVL_Instrument_<TEST_NAME>.class.inc where <TEST_NAME> is the name of the instrument, in lower case.

Likewise, the class name should be NDB_BVL_Instrument_<TEST_NAME>.class.inc and should be placed in lorisdb/project/instruments/

### 2. Add Questions to the Quickform.
    replace all instances of <TEST_NAME> in the template.
    replace <INSTRUMENT TITLE> with the full name of the instrument, mixed case, as it is to be displayed on the web form.
    -in functions _page[1-9], place QuickForm elements, as needed.  See QuickForm documentation for allowable element types.
    -There are some wrappers created, for convenience, in the NDB_BVL_Instrument.class.inc base class (such as addTextElement, addTextAreaElement and addYesNoElement).
    -Modify the _requiredElements array containing <FIRST QUESTION OF EACH PAGE> to include 'Examiner' and the first question of each page (ie. $this->_requiredElements = array('Examiner', 'q_1', 'q_19', 'q_37', 'q_55');
    -A few gotchas regarding particular cases...
    	-add any date elements used to the dateTimeFields array (so that they will be converted between HTML_Quickform and MySQL formats automagically).
	   -add any multiple select elements to the _selectMultipleElements array.  This way they will be tranfered between the database and the QuickForm smoothly.
	   -Quickform element names should not end in "_status".  This word is reserved for the names of select boxes accompanying text fields and causes particular (peculiar?) functionality.

