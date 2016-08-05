**[[HOME|Home]]** > **[[TECHNICAL|Technical]]**

_Under construction_

Documentation includes: 
* [[How to make a LORIS module]]
* [[How LORIS URLs work]]
* [[LORIS module testing]]
* Notes on [[Code Customization]]
* [Schema UML diagram](https://github.com/aces/Loris/wiki/LORIS-database-schema)
* [Schema file (MySQL)](https://raw.githubusercontent.com/aces/Loris/master/SQL/0000-00-00-schema.sql) - Note this is the latest Development branch version.  For release-specific schema, please see the SQL/0000-00-00-schema.sql file in a given release codebase. 
* Some [Developer Workshops](https://github.com/aces/Loris/wiki/Developer-Workshops)
* [How to contribute](https://github.com/aces/Loris/wiki/Development)

Please also see the [LORIS website](http://www.loris.ca) for more information.

***

#### Framework
* Open source MySQL Database Management System (DBMS)
* PHP front-end with an intuitive graphical user interface
* SSL-encrypted security
* CouchDB-based Data Query Tool enabling fast caching and download of large quantities of scalar and multidimensional data
* WebGL-based BrainBrowser Visualization tools for 3D and 4D neuroimaging data
* Data pipelines automate the conversion of neuroimaging file formats
* Built-in removal of identification information for imaging and behavioural data

Requirements : see [LORIS README](https://github.com/aces/Loris)
LORIS will require installation of the following software:
* LINUX (Optimized for Ubuntu 14.04)
* Apache2
* MySQL < 5.7 
* PHP (See Readme for version information)
* php5-json (for Debian/Ubuntu distributions)
* Smarty 3
* Composer package manager