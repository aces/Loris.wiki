**[[HOME|Home]]** > **[[SETUP|Setup]]** > **[[LORIS MODULES|LORIS Modules]]** > **[[CANDIDATE PARAMETERS|Candidate-Parameters]]**

Candidate Parameter fields, displayed in the [[Candidate Information page|Candidate-Information-Page]], store data relevant to the candidate across all timepoints, such as race/ethnicity, comorbidities, blood type, and IDs from other studies. To add new candidate parameters, define each field in the parameter_type table and then populate values in parameter_candidate table.

   1. Create a new Candidate Parameter in the parameter_type table:

      For example, a new field to record each candidate’s assigned Visit plan can be added as follows:

      ```sql
      INSERT INTO parameter_type (Name, Type, Description, SourceFrom, Queryable) VALUES 
('candidate_plan', "enum('6month', '12month')", 'Visit plan for candidate', 'parameter_candidate', 1);
      ```

   2. Add field to the front-end:

       To override the default Candidate Information Page in the front end, copy from the file modules/candidate_parameters/php/NDB_Form_candidate_parameter.class.inc to the project/libraries/ directory and modify by adding a new input field to the php form. Also update mysql statements to retrieve and update the new candidate parameter.  

   3. Populating values in parameter_candidate table:

      Candidate parameter values are added in the Candidate Information page. Using the ParameterTypeID value from the parameter_type table, values can also be added via the MySQL back-end to the parameter_candidate table for individual candidates. Note: values must conform to the field definition provided in the Type column of the parameter_type table, e.g. "enum('6month', '12month')".