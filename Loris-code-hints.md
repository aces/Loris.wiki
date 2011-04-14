### How is the CandID generated

CandID == DCCID

Looks like a random number that is not already used.

`function _generateCandID()`
    `{`
        `// get a database connection`
        `$db =& Database::singleton();`
        `if(PEAR::isError($db)) {`
            `return $db;`
        `}`

        `// generate a candidate id`
        `$candID = rand(CANDIDATE_MIN_CANDID, CANDIDATE_MAX_CANDID);`

        `// make sure the cand id is not used`
        `while($db->pselectOne("SELECT count(CandID) FROM candidate WHERE CandID=:CandID", array(":CandID" => $candID)) > 0) {`
            `// pick a new candidate id`
            `$candID = rand(CANDIDATE_MIN_CANDID, CANDIDATE_MAX_CANDID);`
        `}`

        `return $candID;`
    `}`

How is the CommentId generated

`        $commentID = $candidate->getCandID()`
            `. $candidate->getPSCID()`
            `. $timepoint->getSessionID()`
            `. $timepoint->getSubprojectID()`
            `. $testID`
            `. time();`

