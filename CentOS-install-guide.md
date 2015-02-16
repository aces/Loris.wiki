This is an a guide how to get a LORIS instance Running on CentOS. It has been tested for CentOS version 6.5. 

### System Requirements

Before continuing to the subsequent sections ensure that the following tools are installed.  Sudo permission is required.  This section covers installation and recommended versions of:

 * Apache2
 * PHP
 * PEAR
 * MySQL
 * PHP Composer
 * Smarty 3

The following commands assume that you are working from a bare installation of CentOS, without any of the above programs installed. Run the commands one at a time on the CentOS command-line.

```
sudo yum install httpd
sudo service httpd start
sudo yum install mysql-server
sudo service mysqld start
# sets mysql root password. 
sudo /usr/bin/mysql_secure_installation
sudo yum install php php-mysql 
sudo yum install php-pear
sudo yum install nano
sudo yum install git
# php composer
curl -sS https://getcomposer.org/installer | php
sudo mv composer.phar /usr/bin/composer
# tell services to start on boot
sudo chkconfig httpd on
sudo chkconfig mysqld on
sudo service httpd restart
```

Do a test of apache and php
```
echo "<?php phpinfo(); ?>" > /var/www/html/info.php
```
then visit [http://localhost/info.php](http://localhost/info.php) or the IP address of the machine you are working on, e.g. [http://192.168.33.10/info.php](http://192.168.33.10/info.php). You should see the php info page.

### Setting up users/groups

In this section we'll add a new user `lorisadmin` and give it permission to do administrative tasks.

```
sudo useradd -U -m -s /bin/bash lorisadmin
sudo passwd lorisadmin
sudo nano /etc/sudoers
# the previous command will open the sudoers file for editing. 
# Insert the next line into that file at line 98, then save (ctrl+o) and exit (ctrl+x).
lorisadmin    ALL=(ALL) ALL
su - lorisadmin
```

## Installing LORIS Code Base

This section goes over how to obtain the LORIS code base and setup the database on your local machine.

Download the latest release from the [releases page](https://github.com/aces/Loris/releases) and
extract it to `~/Sites/$projectname`

<i>$projectname ⇾ “loris” or one-word project name</i>

Installing LORIS

Run installer script to install core code, libraries, and MySQL schema (see Loris Installation Schematic). The script will prompt for information, including usernames and folders which it will create automatically.

```
cd ~/Sites/$projectname/tools
./install.sh
```

## 3. Apache configs...

Restart your apache server:

```
sudo apachectl restart
```

You can now access you LORIS sandbox using the url <a>http://localhost/~$username/loris/htdocs</a>

To access your sandbox on another device, replace ```localhost``` with your IP address for your machine.

