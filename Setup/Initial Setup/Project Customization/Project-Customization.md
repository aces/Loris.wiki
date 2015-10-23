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

   Most configuration settings are managed via LORIS' front-end [Configuration Module](https://github.com/aces/Loris/wiki/Configuration-module-14.10).  
Additional configuration settings are also found in the file _project/config.xml_  

  > Note: As of 15.04, settings found in config.xml take precedence over the Configuration Module.  For existing projects it is highly recommended to remove any duplicate/overlapping settings from the config.xml file. 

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

   1. A project's **cohorts or subprojects** are defined in _project/config.xml_:

      ```xml
      <subprojects><!-- used to define battery of measures -->
          <subproject> 
              <id>1</id>
              <title>$Subproject1</title>
              <options>
                  <useEDC>false</useEDC>
              </options>
          </subproject>
      </subprojects>
      ```

      If using **Estimated Date of Confinement** (EDC) instead of Date of Birth, enable "Use EDC" settings both for the whole project via the Configuration module, as well as for each applicable cohort/subproject in the config.xml file.

   2. If **multiple projects** are involved in a study:

      1. Enable multi-project support: In the Configuration module under the "Study variables" section, go to the field "Whether or not study involves more than one project where each project has multiple cohorts/subprojects" and enter "true".
      2. For each project, populate the project ID and title in _project/config.xml_:

         ```xml
         <Projects>
             <project>
                 <id>1</id>
                 <title>$Project1</title>
             </project>
         </Projects>
         ```

      3. Define all projectID-subprojectID relationships by populating the project_rel table, e.g.

         ```sql
         INSERT INTO `project_rel` VALUES (1,1),(1,2),(2,3);
         ```

   3. **Visit labels** (timepoints) are defined in config.xml:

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

   4. **Visit Windows**:

      This table must be populated with visit labels - the Imaging Pipeline critically depends on this.  To populate with visit labels, run tools/populate_visit_windows.php - or manually insert study-specific information:

      ```sql
      INSERT INTO Visit_Windows (Visit_label,  WindowMinDays, WindowMaxDays, OptimumMinDays, OptimumMaxDays, WindowMidpointDays) VALUES ('V1', '0', '100', '40', '60', '50');
      ```

      > If age is a not critical factor in study visit scheduling, define Min value as 0, and Max value as 39999.

   5. **Customizable Identifiers**:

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