**[[HOME|Home]]** > **[[SETUP|Setup]]** > **[[LORIS SCRIPTS IN THE TOOLS/ DIRECTORY|LORIS scripts in the tools  directory]]**

***

- [assign_missing_instruments.php](#assign_missing_instrumentsphp)

***

This section is under construction.

> Note: scripts may generate PHP Notice messages, which is normal and should not affect output.

### assign_missing_instruments.php

Adds instruments to test battery for candidates after timepoints have already been started and populated. By default this script will only print (but not add) instruments detected missing from candidate timepoints according to the current test battery definitions. Add the command-line argument “confirm” to populate these missing instruments in the database.