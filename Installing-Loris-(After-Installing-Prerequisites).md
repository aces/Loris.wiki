The following details steps for **Ubuntu 16.04**. _Your mileage may vary_.

# Assumptions
1. You are on Ubuntu 16.04; `lsb_release -a` should say Ubuntu 16.04
1. You'll be ssh'ing into a remote machine. If you are not, just ignore the steps that tell you to `ssh`

# Getting Prerequisites
1. `ssh` into your remote machine as a user in the `sudo` group (like `root`)
1. Run the following commands in sequence. If you get an error at any of the steps, troubleshoot them before continuing.
1. `sudo apt-get update`
1. If you'll be hosting the database locally, `sudo apt-get install mysql-server`
1. If you'll be hosting the database externally, `sudo apt-get install mysql-client`
1. `sudo apt-get install -y git zip apache2 sudo curl wget python-software-properties software-properties-common`
1. `sudo add-apt-repository ppa:ondrej/php`
1. `sudo apt-get update`
1. `sudo apt-get install -y php7.0 php7.0-mysql php7.0-xml php7.0-json php7.0-mbstring`
1. `sudo apt-get install -y composer`
1. `sudo apt-get install -y libapache2-mod-php7.0`
1. `sudo a2enmod php7.0`
1. `sudo service apache2 restart`

> To future maintainers of this documentation,
>
> PHP extensions list populated with:
>
> ```` for e in `composer show --tree | grep -oP '\-\-\K(ext-[a-zA-Z0-9-][a-zA-Z0-9-]*)' | sort | uniq | sed 's/ext-//g'`; do sudo dpkg -l | grep -wo php7.0-$e; done; ````
>
> `php7.0-json` and `php7.0-mbstring` are just needed by the Loris code base for `json_encode()/json_decode()`, and for the user account module, respectively.

-----

> To future maintainers of this documentation,
>
> If you need to know the exact names of the PHP extensions to install, run the following command,
>
> `sudo apt-cache pkgnames | grep php7 | sort`
>
> For example, `ext-xml` will have the package name `php7.0-xml`, which should be found on the output.

-----

To figure out if you have a specific package installed,

`sudo dpkg -l | grep <partial-or-whole-package-name>`

So, to figure out if you have `php7.0-xml`, run `sudo dpkg -l | grep php7.0-xml`

So, to figure out if you have `libapache2-mod-php<version>`, run `sudo dpkg -l | grep libapache2-mod` (remember that partial package names work)

-----

# Terminology
+ `<unix-user>` = The unix user you ssh with
+ `<loris-release-url>` = The latest Loris release URL
+ `<project-name>` = The name of your project
+ `<loris-directory>` = The name of the Loris install  directory
+ `<loris-host-name>` = The host name of your Loris install (eg. www.example.com)
+ `<loris-url>` = `<loris-host-name>` with a scheme; typically `http://` or `https://` (eg. http://www.example.com)
+ `<mysql-host-name>` = The host name of your MySQL server (You usually append `:3306` to it. Maybe `localhost`?)
+ `<mysql-database>`  = The database of your Loris install hosted on your MySQL server (Or, if you're not familiar with MySQL, the "schema")
+ `<mysql-admin-username>` = The username of your MySQL admin account (Should have all privileges or all privileges for `<mysql-database>`)
+ `<mysql-admin-password>` = The password of your MySQL admin account
+ `<mysql-user-username>` = The username of your MySQL user account (Should have `SELECT, INSERT, UPDATE, DELETE, CREATE, DROP, REFERENCES, CREATE TEMPORARY TABLES, LOCK TABLES` granted on `<mysql-database>.*`)
+ `<mysql-user-password>` = The password of your MySQL user account

# Terminology - Glossary for credentials referenced elsewhere in this Wiki
+ `<unix-user>` = `lorisadmin` <-- A literal string
+ `<loris-release-url>` = No equivalent
+ `<project-name>` = `$projectname`
+ `<loris-directory>` = `$projectname`
+ `<loris-host-name>` = `$yourHostName/_$yourhost_`
+ `<mysql-host-name>` = `$dbhost`
+ `<mysql-database>`  = `$dbname`
+ `<mysql-admin-username>` = `lorisDBadmin` <-- A literal string
+ `<mysql-admin-password>` = `$newpassword`
+ `<mysql-user-username>` = `lorisuser` <-- A literal string
+ `<mysql-user-password>` = No equivalent

# Creating a user for Loris

You may choose to run everything on `root` but that is not necessarily desirable...

1. ssh into your remote machine as a user in the `sudo` group (like `root`)
1. Run `sudo useradd -U -m -G sudo -s /bin/bash <unix-user>`
1. Run `sudo passwd <unix-user>`
1. Run `su - <unix-user>`
1. You should now be ssh'd  as `<unix-user>`

*In this example, `loris-install-dude` is the `<unix-user>`*

[[img/Installing-Loris-After-Installing-Prerequisites/creating-user-create.png]]

# Creating a directory for Loris

Make sure you're ssh'd as `<unix-user>`

1. Run `cd /var/www` (Or where your `apache2` is serving files from)
1. Run `sudo mkdir -m 775 -p <loris-directory>`
1. Run `sudo chown <unix-user>.<unix-user> <loris-directory>`

> If `cd /var/www` fails, saying the directory does not exist, make sure you have apache2 installed and that the directory `/var/www` is readable (and, later, writable) by the current unix user (which should be the case)

> To check if you have apache2 installed, run `apache2 -v`. If you get an error, you do not have apache2 installed and should go install it with `sudo apt-get install apache2`

*In this example, `LorisInstall` is the `<loris-directory>`*

[[img/Installing-Loris-After-Installing-Prerequisites/create-dir-create.png]]

# Getting the Release URL

> Developers, ignore this. Move on to [Instructions for developers](#instructions-for-developers).
>
> If you're a non-developer that wants to use Git, ignore this. Move on to [Instructions for developers](#instructions-for-developers).

1. Go to the [Loris repository](https://github.com/aces/Loris)
1. Look for "releases"
1. Click it
1. Look for the "Latest release" label
1. Look for the "Source code" URL(s)
1. *Right-click* the `.zip` URL
1. Copy the URL (AKA "link address")
1. You now have the `<loris-release-url>`

*The "releases" location:*

[[img/Installing-Loris-After-Installing-Prerequisites/release-location-zoomed-2.png]]

*The "Latest release" and "Source code" locations:*

[[img/Installing-Loris-After-Installing-Prerequisites/release-latest-zoomed-2.png]]

# Downloading Loris

> Developers, ignore this. Move on to [Instructions for developers](#instructions-for-developers).
>
> If you're a non-developer that wants to use Git, ignore this. Move on to [Instructions for developers](#instructions-for-developers).

Make sure you're ssh'd as `<unix-user>`

1. Run `cd /var/www` (Or where your `apache2` is serving files from)
1. Run `cd <loris-directory>`
1. Run `sudo wget <loris-release-url> -O release.zip`
1. Run `sudo unzip release.zip`
1. Run `ls`
1. You'll see a directory name that looks like `Loris-XX.X.X`, we'll call it `<loris-release-directory>`
1. Run `sudo mv <loris-release-directory> Loris`
1. Run `ls`
1. You should see that `<loris-release-directory>` has been renamed to `Loris`
1. Run `sudo rm release.zip`

*Downloading and unzipping:*

[[img/Installing-Loris-After-Installing-Prerequisites/download-unzip.png]]

*Renaming and cleaning up:*

[[img/Installing-Loris-After-Installing-Prerequisites/rename-clean-up.png]]

# Instructions for developers

Non-developers may ignore this. It involves using Git.

1. Do everything [here](Setting-Up-Git) first

# Running the Install Script

> If the install script installs **`composer`** for you, **delete** it immediately. You should install `composer` **separately** using `sudo apt-get install composer` or an equivalent command.

Make sure you're ssh'd as `<unix-user>`

1. Run `cd /var/www` (Or where your `apache2` is serving files from)
1. Run `cd <loris-directory>`
1. Run `cd Loris/tools`
1. Run `sudo ./install.sh`
1. Fill in your `<project-name>` (You get to choose what it is)
1. Determine if you want `install.sh` to configure apache2 for you
1. Key in `<unix-user>`'s password
1. Wait
1. Installation complete

> If you get an error in the install step, you might be missing `ext-xml`. The prerequisites are listed at the top of this page and `ext-xml` is one of them. To resolve this, run `sudo apt-get install php<version>-xml`. If you're running PHP 7.0, it will be `sudo apt-get install php7.0-xml`. If you're running PHP 7.1, it will be `sudo apt-get install php7.1-xml`.

*In this example, `LorisInstall` is also the `<project-name>` for consistency. Your project name shouldn't differ too much from your `<loris-directory>`.*

[[img/Installing-Loris-After-Installing-Prerequisites/install.png]]

# Configuring Apache2

Assuming you let the install script configure apache2 for you but it didn't work out for some reason.

1. Run `sudo a2enmod rewrite`
1. Run `sudo a2ensite <project-name>`
1. Run `sudo service apache2 restart`

[[img/Installing-Loris-After-Installing-Prerequisites/install-a2.png]]

# MySQL Administrator Account

1. Figure out the `<mysql-host-name>` (maybe `localhost`?)
1. Create a `<mysql-database>` for Loris (Optional)
1. The `<mysql-admin-username>` should have **ALL** privileges granted on `<mysql-database>` (Or all privileges on the entire MySQL server, like `root`)
1. Don't forget your `<mysql-admin-password>`!

# MySQL User Account

1. The `<mysql-user-username>` should have `SELECT, INSERT, UPDATE, DELETE, CREATE, DROP, REFERENCES, CREATE TEMPORARY TABLES, LOCK TABLES` granted on `<mysql-database>.*`
1. Don't forget your `<mysql-user-password>`!

# Installing the Database #1

> If you are installing "Raisinbread", **DO NOT PROCEED**. If you don't know what "Raisinbread" is or are not installing it, please proceed.

> Instructions for Raisinbread are [here](https://github.com/aces/loris-developer-kit/wiki/Installing-the-Raisinbread-Sample-Data-Set)

1. Figure out your `<loris-url>`
1. Open your internet browser
1. Navigate to `<loris-url>/installdb.php`
1. Fill in `<mysql-host-name>` (maybe `localhost`?)
1. Fill in `<mysql-admin-username>`
1. Fill in `<mysql-admin-password>`
1. Fill in `<mysql-database>`
1. If you're a summer student, chances are, your database will have already been created for you. So, check the **Use Existing Database** checkbox.
1. If you're a summer student, chances are, you installed a sample data set. So, check the **Do Not Install** checkbox.
1. Submit

[[img/Installing-Loris-After-Installing-Prerequisites/install-db-admin-zoomed-3.png]]

# Installing the Database #2

1. Fill in `<mysql-user-username>`
1. Fill in `<mysql-user-password>`
1. If you're a summer student, chances are, your MySQL user will have already been created for you. So, check the **Already Created** checkbox.
1. Fill in `<loris-admin-username>`, you get to decide on whatever it is!
1. Fill in `<loris-admin-password>`, you get to decide on whatever it is!
1. **Don't forget your `<loris-admin-username>` and `<loris-admin-password>`!**
1. Submit
1. A `config.xml` file will have been created at `<loris-directory>/Loris/project`
1. The `project` folder is where your *custom* files go, all files in the folder are ignored by git

*Filling in information:*

[[img/Installing-Loris-After-Installing-Prerequisites/install-db-user-zoomed-3.png]]

*Done!*

[[img/Installing-Loris-After-Installing-Prerequisites/install-db-done-zoomed-2.png]]

# Logging In to the Loris Admin Panel

1. Open your internet browser
1. Navigate to `<loris-url>`
1. Fill in `<loris-admin-username>`
1. Fill in `<loris-admin-password>`
1. Log in
1. Maybe add your username and password to a password manager?

[[img/Installing-Loris-After-Installing-Prerequisites/log-in-zoomed-3.png]]

# Help! `<loris-url>` is loading a blank white page!
# Help! `<loris-url>` is saying it cannot read/write `templates_c`!

Check the following

1. The `'base'` path is configured correctly (this should be the case if done automatically).
The path has to end with a forward slash `/` and should look like, `/var/www/<loris-directory>/Loris/`.
1. That `<loris-directory>/Loris/smarty/templates_c` exists; if it doesn't,
    1. `cd <loris-directory>/Loris/smarty`
    1. `sudo mkdir templates_c`
    1. `sudo chmod 777 templates_c`

1. That `<loris-directory>/Loris/smarty/templates_c` is owned by `www-data` (Run `ls -al` to check) or has `777` permissions (Not ideal but `install.sh` does something similar, Run `sudo chmod 777 <loris-directory>/Loris/smarty/templates_c`)
