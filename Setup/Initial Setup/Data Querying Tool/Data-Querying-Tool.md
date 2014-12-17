**[[HOME|Home]]** > **[[SETUP|Setup]]** > **[[DATA QUERY TOOL|Data-Querying-Tool]]**

The [Data Query Tool](http://github.com/aces/Data-Query-Tool) is an open-source extension of LORIS which enables users to query and download datasets. Front-end users can design and store queries to extract any data available in LORIS, including imaging data. 

Please see the [Data Query Tool Readme](http://github.com/aces/Data-Query-Tool) (in beta) for installation instructions.  Detailed instructions for some systems are available in the [DQT repository wiki](https://github.com/aces/Data-Query-Tool/wiki) 

### Note on loading data from LORIS: 

The [Data Dictionary](https://github.com/aces/Loris/wiki/LORIS-Modules#data-dictionary-tool) must be generated before attempting to load data into the Data Query Tool.  CouchDB_Import*.php scripts are provided in the tools/ directory to push Demographic, Instrument, MRI and Radiological Review data from LORIS into the DQT. Note that CouchDB_Import_Demographics.php must be run first. 

### Help
 A User Guide is available within the DQT's Help section, by clicking on Question Mark icon in top menu bar.