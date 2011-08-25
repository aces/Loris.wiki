## ID definitions

Each candidate scan is identified by 2 ID and 1 visit label.

**PSCID == Patient ID** : unique identifier, site-specific

**CandID == DCCID** : unique identifier generated at the data centre level

**Visit label** : used to differentiate between the various visits a patient can be subjected to

# Rules Chosen for the FASD project

1- The **PSCID** must start with the center-specific letter followed by 4 digits (examples below)

K0001, Queen's University, Kingston, Ontario

E0001, University of Alberta, Edmonton, Alberta

W0001, Manitoba FASD Centre, Winnipeg, Manitoba

C0001, Children's Hospital of Eastern Ontario (CHEO), Ottawa, Ontario

L0001, Lakeland Centre for FASD, Cold Lake, Alberta

V0001, BC Children's and Women's Hospital, Vancouver, British Columbia 

2 - The **CandID** must be 6 random digits (example : 990776)

3 - The **Visit label** must start by the letter V followed by 2 digits (example : V01)

# A) Generation of IDs using Loris Interface

The generation of these IDs are defined in **config.xml** and the **psc** table.

## PSCID

### psc table

The table named : **psc** has information about the siteID.

The fields : Alias and MRI_alias represent the first part of the PSCID.

In this example : **K**, that will be used to create PSCID (**K**0001)

psc table example :

     (`CenterID`, `Name`, `PSCArea`, `Address`, `City`,   `StateID`, `ZIP`, `Phone1`, `Phone2`, `Contact1`, 
     `Contact2`, `Alias`,   `MRI_alias`, `Account`, `Study_site`) VALUES
     (1, 'kingston', 'BC', '', 'Vancouver', 0, '', '', '', '', '', 'K', 'K', '', 'Y');

### config.xml

Chosen rule = siteAbbrev + 4 digits (example : K**0001**)

      <PSCID>
          <generation>?????</generation>
          <structure>
          <seq type="siteAbbrev"/>
          <seq type="numeric" length="4"/>
          </structure>
      </PSCID>

'structure' can be several choices:

* siteAbbrev: this option means you will only be able to register candidates from your site
* alpha: any alphabetic character
* alphanumeric: any alphabetic or numeric character
* numeric: any numeric character
* static: any static string, such as <seq type="static">foo</seq> will require that the string "foo" is there
* set: If there's a | in it, it will be a | delimited list of options, otherwise a bunch of single character options. So <seq type="set">foo|bar</seq> needs to be either foo or bar, while <seq type="set">abc</seq> needs to be a, b, or c.  For the NeuroDevNet project we used <seq type="set">KEWCLV</seq>.


'generation' can be one of two choices : sequential or user

**sequential** : the id is automatically generated. for the PSCID and CandID.

**user** : the user is prompted to enter the value that must follow the defined rules.

## CandID

The CandID is a random 6-digit number generated in Candidate.class.inc (example : 990776).

### Candidate.class.inc

     define('CANDIDATE_MIN_CANDID', 100000);
     define('CANDIDATE_MAX_CANDID', 999999);

      function _generateCandID()
     {
        // get a database connection
        $db =& Database::singleton();
        if(PEAR::isError($db)) {
        return $db;
        } 

        // generate a candidate id
        $candID = rand(CANDIDATE_MIN_CANDID, CANDIDATE_MAX_CANDID);

        // make sure the cand id is not used
        while($db->pselectOne("SELECT count(CandID) FROM candidate WHERE CandID=:CandID", array(":CandID" => $candID)) > 0) {
        // pick a new candidate id
        $candID = rand(CANDIDATE_MIN_CANDID, CANDIDATE_MAX_CANDID);
        }

        return $candID;
     }

## Visit Label

        <visitLabel subprojectID="1">
            <generation>?????</generation>
            <regex>/^V[0-9]{2}$/i</regex>
            <suggest>V%value%</suggest>
            <length>3</length>
            <labelSet>
                <item value="V01">visit1</item>
                <item value="V02">visit2</item>
                <item value="V03">visit3</item>
                <item value="V04">visit4</item>
                <item value="V05">visit5</item>
            </labelSet>
        </visitLabel>

'generation' can be one of two choices : sequential or user

**sequential** : The visit label is set with static values (item values).

**user** : the user is prompted to enter the value that must follow the defined regex rule and length.

# B) Generation of IDs using the pipeline

## AnonymizeTool

The AnonymizeTool will check that the patient Name provided is correct based on regex rules located in file Config.java.

Current Rule:

The first letter must be K.

     public String centerNames= "K";

followed by 4 digits, then a 6-digit CandID, and a 3-digit visit label.

      private String[] patientNameRegexps = {
			centerNames + "[0-9]{4}_[0-9]{6}_V[0-9]{2}"};

**!!! However, it never checkes that the CandID actually match the PSCID in the database!!!**

## tarchiveLoader script

The script calls the profile (e.g. ./neurodb/nicolas). The method getSubjectIDs (see below) gets the Patient ID and Patient Name from the tarchive table.

It extracts the visit label from the patient Name (**!!! Changed !!!**).

    sub getSubjectIDs {
    my ($patientName, $patientID, $scannerID, $dbhr) = @_;
    my %subjectID;
    
    # PSCID stored in patientID
    $subjectID{'PSCID'} = $patientID;

    ### DEPRECATED !!!
    # The visit label is stored as last three numbers of patientID
    # $subjectID{'PSCID'} =~ s/((\d){3})$//;
    # print "\nData found for : $subjectID{'PSCID'} \n";    # $subjectID{'visitLabel'} = int($1);

    ######################################################
    # find the visit label in the patient Name
    ######################################################
    $subjectID{'visitLabel'} = substr($patientName, -3);

    # CandID not stored in DICOM...  must look up from DB given PSCID
    $subjectID{'CandID'} = NeuroDB::MRI::lookupCandIDFromPSCID($subjectID{'PSCID'}, $dbhr);
 
    # This is needed for any study. You may set it to 0 or 1 or actually use MRI.pm
    $subjectID{'subprojectID'} = 1;
    # $subjectID{'subprojectID'} = NeuroDB::MRI::getObjective(\$subjectID, $dbhr);
    
    return \%subjectID;
    }

The visit Label is used at STEP 6 of the tarchiveLoader to find the session. If no session with this visit label exists, it will create a new session:

     $query = "INSERT INTO session SET CandID=".$dbh->quote($subjectIDref->{'CandID'}).",  
     Visit_label=".$dbh->quote($subjectIDref->{'visitLabel'}).",

     CenterID=$centerID, VisitNo=$newVisitNo, Current_stage='Not Started', Scan_done='Y', Submitted='N', 
     SubprojectID=".$dbh->quote($objective);

example :

     INSERT INTO session SET CandID='990776', Visit_label='4', CenterID=1, VisitNo=7, Current_stage='Not 
     Started', Scan_done='Y', Submitted='N', SubprojectID='1'

## Questions

**1- Why is PSCID blank in the session table?**

**2 - In the anonymizeTool the patientID is not checked though it is inserted later in the candidate table**

**3 - In the pipeline, why do patient ID and patientName have redundant information (ex: K0000)**

**4- The CandID entered in the Patient Name is not checked neither is it really used in the pipeline**