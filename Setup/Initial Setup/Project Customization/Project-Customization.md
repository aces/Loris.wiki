**[[HOME|Home]]** > **[[SETUP|Setup]]** > **[[PROJECT CUSTOMIZATION|Project Customization]]**

***

1. [Configuration settings](#configuration-settings)
2. [Setup backend MySQL user](#setup-backend-mysql-user)
3. [Populating LORIS front-end users via MySQL](#populating-loris-front-end-users-via-mysql)
4. [Study sites](#study-sites)
5. [Study Variables](#study-variables)
6. [Useful Apache configuration options](#useful-apache-configuration-options)

***
1. ### Configuration settings

   Most configuration settings are managed via LORIS' front-end [Configuration Module](https://github.com/aces/Loris/wiki/Configuration-module-14.10) (Admin menu).  
Additional configuration settings are also found in the file _project/config.xml_  

  > Note: As of 15.04, settings found in config.xml take precedence over the Configuration Module.  For existing projects it is highly recommended to remove any duplicate/overlapping settings from the config.xml file. 

   #### Troubleshooting Configuration settings

   If Loris is having trouble with critical path settings impacting the front-end (e.g. finding the main codebase or the css), it may be difficult to use the front-end Configuration module to correct these path settings.  These path variables can also be accessed and updated via the back-end, where they are stored in the Config database table.  

   To list all configuration settings from the back-end, the following query can be run in the MySQL command line: 
   ```sql
    SELECT c.ConfigID, cs.Name, cs.Label, c.Value, cs.Description FROM Config c, ConfigSettings cs WHERE cs.ID=c.ConfigID;
   ```

   To list all path settings (subset of configuration settings), append the following to the above query : 
   ```sql
      AND cs.Parent IN (SELECT ID FROM ConfigSettings WHERE Label ='Paths') ;
   ```

2. ### Setup backend MySQL user

   Create a new MySQL user for developer purposes (e.g. lorisDBadmin) to execute all back-end transactions, both in configuration and in day-to-day operations (i.e. not MySQL root):

   ```sql
   GRANT ALTER, DROP, CREATE, UPDATE, INSERT, SELECT, DELETE, CREATE TEMPORARY TABLES, LOCK TABLES  on $dbname.* to 'lorisDBadmin'@'$dbhost' IDENTIFIED BY '$newpassword' WITH GRANT OPTION ;
   ```

3. ### Populating LORIS front-end users via MySQL

   The installation script adds admin user/password, associated with a dummy email address which should be changed. Additional users and permissions are added in the User Accounts page. For clarity and uniqueness, it is recommended to use an email address as username. To set/reset a user password via MySQL command line:

   ```sql
   UPDATE users SET Password_hash=NULL, Password_md5=concat('aa',MD5('aa$password')) WHERE UserID=$username;
   ```

4. ### Study sites

   Populate the psc table per Project Study Center (PSC). Default schema includes Data Coordinating Center DCC entry (CenterID=1). Insert additional sites as follows, starting with CenterID=2:

   ```sql
   INSERT INTO psc (CenterID, Name, Alias, MRI_alias, Study_site) VALUES ('2','Montreal','MTL','MTL','Y');
   ```

5. ### Study Variables

   #### i. Subprojects or cohorts
   A project's **subprojects or cohorts** are defined in the Configuration module, which can be found in LORIS under the Admin menu.  Click on "To configure study subprojects click here."
  
   Note that **[[Visit labels|Project-Customization#iii-visit-labels]]** must be defined separately for each subproject in the file _project/config.xml_

   If subjects are **pre-natal**, use the **Estimated Date of Confinement** (EDC) features (i.e. due date) instead of Date of Birth.  This should enabled within the Configuration module in two places: first under the Study variables section set "Use EDC" to true for the entire Loris database, and second, "Use EDC" should be enabled in the subproject settings for each applicable subproject.

   #### ii. If multiple Projects are involved in a study

      1. Enable multi-project support: In the Configuration module under the "Study variables" section, set the field "Use Projects" to true.  After changing this setting, be sure to refresh the Configuration module page.
      2. To define Project labels and recruitment targets, within the Configuration module click on the link at the top of the page indicating "To configure study projects click here." 
For each project, enter the Project label and (optional) recruitment target, and click Save.  Note that if your current page is titled "New Project", you cannot edit an existing project's settings, as you will instead be creating a new project. Deleting a defined project can be done through the project table in the MySQL back end. 

      3. Define all projectID-subprojectID relationships by populating the project_rel table, e.g.

         ```sql
         INSERT INTO `project_rel` VALUES (1,1),(1,2),(2,3);
         ```

   #### iii. Visit labels

   Visit labels or **timepoints** are defined in the file _project/config.xml_:

      ```xml
      <visitLabel subprojectID="1">
          <generation>sequence</generation> 
          <regex>/^[A-Z0-9]{2}$/i</regex>
          <length>2</length>
          <suggest>V%value%</suggest>       <!--  %value% will be substituted for the next unique number  -->
          <labelSet>
              <item value="V1">V1 label description</item>   
              <item value="V2">V2 label description</tem>   
          </labelSet>
       </visitLabel>
       ```

      > **Note:** `<generation>` can be set to either 'sequence' to show a drop-down select box of visit labels in the front end, or 'user' for manual entry into a text box. However, it is recommended to use 'sequence', and populate `<labelSet>` with one `<item>` per visit label, replacing %value% with {V1, V2, etc} per example above.

   #### iv. Visit Windows

      This table must be populated with visit labels - the Imaging Pipeline critically depends on this.  To populate with visit labels, run tools/populate_visit_windows.php - or manually insert study-specific information:

      ```sql
      INSERT INTO Visit_Windows (Visit_label,  WindowMinDays, WindowMaxDays, OptimumMinDays, OptimumMaxDays, WindowMidpointDays) VALUES ('V1', '0', '100', '40', '60', '50');
      ```

      > If age is a not critical factor in study visit scheduling, define Min value as 0, and Max value as 39999.

   #### v. Customizable Participant Identifiers

      **PSCID** (Project Study Centers ID) may contain the site abbreviation, followed by sequential or randomized digits (e.g. 'MTL0006'). **CandID** (Candidate ID), also known as the **DCCID**, is a unique randomized ID generated upon candidate registration (e.g. '436792'), for complete site anonymization.

      ```xml
      <PSCID> <!-- Ex 1: generation type is user-->
          <generation>user</generation> 
          <structure>
              <seq type="alphanumeric" minLength="4"/> <!-- Ex: AAA1-->
          </structure>
      </PSCID>
      <PSCID> <!-- Ex 2: generation type is sequential-->
          <generation>sequential</generation> 
          <structure>
              <seq type="siteAbbrev"/>
              <seq type="numeric" minLength="4"/> <!-- Ex: AAA1111 -->
          </structure>
      </PSCID>
      <PSCID> <!-- Ex 2: generation type is random-->
          <generation>random</generation> 
          <structure>
              <seq type="siteAbbrev"/>
              <seq type="numeric" minLength="4"/> <!-- Ex: AAA1111 -->
          </structure>
      </PSCID>
      ```

6. ### Useful Apache configuration options

   Session timeout, file upload maximum size, and other parameters can be configured in Apache by adding the following lines to /etc/php5/apache2/php.ini:

   ```
+session.gc_maxlifetime 10800
+max_execution_time     10800
+upload_max_filesize    1024M
+post_max_size          1024M
   ```

**[[NEXT: (3) Behavioural Database|Behavioural-Database]]**