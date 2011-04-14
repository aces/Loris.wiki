1 - The program needs pear libraries in order to work. Here is the screen shot on what was installed in Montreal :

Note that not all libraries are used and that we might be missing some or some version might not work.

![form](https://github.com/stgeorgn/Loris-Trunk/blob/master/docs/wikiImages/pearList.png?raw=true)

2 - The neurodb folder needs to be placed in /var/www/ and the database dump needs to be imported into a database named loris.

3 - Go to your php.ini file and add this line :

` include_path = ".:/usr/share/php:/usr/share/pear:/var/www/neurodb/project/libraries/:/var/www/neurodb/php/libraries"`

4 - Your configuration file is /var/www/neurodb/project/config.xml and needs to be changed to connect to the loris database

`<database>`

`<host>localhost</host>`

`<username>USERNAME</username>`

`<password>PASSWORD</password>`

`<database>loris</database>`

`<name>Local Development Database</name>`

`<!--quatdatabase>loris_quat</quatdatabase->`

`<quatUser>USERNAME</quatUser>`

`<quatPassword>PASSWORD</quatPassword-->`

`</database>`

5 - You can now access the web application using : http://localhost/neurodb/htdocs/main.php ( you can map neurodb/htdocs to your desired url later)

username and password : admin/admin
