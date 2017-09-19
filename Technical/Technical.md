**[[HOME|Home]]** > **[[TECHNICAL|Technical]]**

_Under construction_

* [[How to contribute|Development]]
* [Coding Standards (docs/)](https://github.com/aces/Loris/blob/master/docs/CodingStandards)
* [[Code Review Checklist]]
* [Pull Request template (available after 17.0 release)](https://github.com/aces/Loris/blob/master/PULL_REQUEST_TEMPLATE.md)
* [[Updating your Loris]]
* Notes on [[Code Customization]]

Documentation includes: 
* Readmes in the repo including [Front-End Developer Guide to LORIS](https://github.com/aces/Loris/blob/master/LORIS_react.README.md)
* [[LORIS Dictionary/Glossary|LORIS-Dictionary]]
* [[How to make a LORIS module]]
* [[How LORIS URLs work]]
* [[Guide to Loris React components]]
* [Working with React (Readme)](https://github.com/aces/Loris/blob/master/LORIS_react.README.md)
* [[About superuser]]
* [[Developer's Instrument Guide]]
* [[LORIS module testing]]
* [Schema UML diagram](https://github.com/aces/Loris/wiki/LORIS-database-schema)
* Schema files (MySQL): from the [Latest Release: SQL/0000*.sql files](https://github.com/aces/Loris/tree/master/SQL)
* Some [Developer Workshops](https://github.com/aces/Loris/wiki/Developer-Workshops) given in 2015

Other Readmes are available in the codebase.
> Note: Module-specific set-up instructions (if any have been written) are typically included in a Readme under the modules/_$modulename_/ directory.

Please also see the [LORIS website](http://www.loris.ca) for more information.

***

#### Framework
* Open source MySQL Database Management System (DBMS)
* PHP front-end with an intuitive graphical user interface
* SSL-encrypted security
* mobile-friendly (Bootstrap)
* enabling direct participant data entry for at-home questionnaires
* CouchDB-based Data Query Tool enabling fast caching and download of large quantities of scalar and multidimensional data
* WebGL-based BrainBrowser Visualization tools for 3D and 4D neuroimaging data
* Data pipelines automate the conversion of neuroimaging file formats
* Built-in removal of identification information for imaging and behavioural data

Requirements : 
LORIS will require installation of the following software -- please see either the [LORIS README from the latest release](https://github.com/aces/Loris/tree/master) or the [Development branch README](https://github.com/aces/Loris) for important information on specific versions required for dependencies
* LINUX (Ubuntu or CentOS recommended)
* Apache2
* MySQL 5.7 
* PHP
* php5-json (for Debian/Ubuntu distributions)
* Smarty 3
* Composer package manager