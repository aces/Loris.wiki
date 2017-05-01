# Assumptions
1. You have a LAMP stack (Linux, Apache, MySQL, PHP); Apache2, MySQL 5.7, PHP 7
1. You have [composer](https://getcomposer.org/)
1. You'll be ssh'ing into a remote machine
1. You have the following PHP extensions: `ext-dom,ext-json,ext-pcre,ext-pdo,ext-reflection,ext-simplexml,ext-spl,ext-tokenizer,ext-xml,ext-xmlwriter`

PHP extensions list populated with:
`composer show --tree | grep -oP '\-\-\K(ext-[a-zA-Z0-9-][a-zA-Z0-9-]*)' | sort | uniq | tr '\n' ',' | awk '{print $1"\n"}'`

The following details steps for Ubuntu. Your mileage may vary.

# Terminology
+ `<unix-user>` = The unix user you ssh with
+ `<project-name>` = The name of your project
+ `<loris-directory>` = The name of the Loris install  directory
+ `<loris-host-name>` = The host name of your Loris install (eg. https://www.example.com)
+ `<mysql-host-name>` = The host name of your MySQL server (You usually append `:3306` to it. Maybe `localhost`?)
+ `<mysql-database>`  = The database of your Loris install hosted on your MySQL server (Or, if you're not familiar with MySQL, the "schema")
+ `<mysql-admin-username>` = The username of your MySQL admin account (Should have all privileges or all privileges for `<mysql-database>`)
+ `<mysql-admin-password>` = The password of your MySQL admin account
+ `<mysql-user-username>` = The username of your MySQL user account (Should have `SELECT, INSERT, UPDATE, DELETE, CREATE, DROP, REFERENCES, CREATE TEMPORARY TABLES, LOCK TABLES` granted on `<mysql-database>.*`)
+ `<mysql-user-password>` = The password of your MySQL user account
+ `<git-username>` = The username you registered for Github with
+ `<git-clone-url>` = The URL you clone with `git clone`
+ `<git-name>` = The `user.name` you configure git with (Maybe your real name or a cool online profile name?)

# For ones used to `$terminology`
+ `<unix-user>` = `lorisadmin` <-- A literal string
+ `<project-name>` = `$projectname`
+ `<loris-directory>` = `$projectname`
+ `<loris-host-name>` = `$yourHostName/_$yourhost_`
+ `<mysql-host-name>` = `$dbhost`
+ `<mysql-database>`  = `$dbname`
+ `<mysql-admin-username>` = `lorisDBadmin` <-- A literal string
+ `<mysql-admin-password>` = `$newpassword`
+ `<mysql-user-username>` = `lorisuser` <-- A literal string
+ `<mysql-user-password>` = No equivalent
+ `<git-username>` = No equivalent
+ `<git-clone-url>` = No equivalent
+ `<git-name>` = No equivalent

# Instructions for those that just want to use Loris *Now*
1. [Creating a user for Loris](#Creating-a-user-for-Loris)
1. [Creating a directory for Loris](#Creating-a-directory-for-Loris)
# Instructions For Developers
Do everything below, from start to finish.

# Creating a user for Loris

You may choose to run everything on `root` but that is not necessarily desirable...

1. ssh into your remote machine as a user in the `sudo` group (like `root`)
1. Run `sudo useradd -U -m -G sudo -s /bin/bash <unix-user>`
1. Run `sudo passwd <unix-user>`
1. Run `su - <unix-user>`
1. You should now be ssh'd  as `<unix-user>`

In this example, `loris-install-dude` is the `<unix-user>`
[[img/Installing-Loris-After-Installing-Prerequisites/creating-user-create.png]]

# Creating a directory for Loris

Make sure you're ssh'd as `<unix-user>`

1. Run `cd /var/www` (Or where your `apache2` is serving files from)
1. Run `sudo mkdir -m 775 -p <loris-directory>`
1. Run `sudo chown <unix-user>.<unix-user> <loris-directory>`

In this example, `LorisInstall` is the `<loris-directory>`
[[img/Installing-Loris-After-Installing-Prerequisites/create-dir-create.png]]

# Registering

1. [Register](https://github.com/) a Github account
1. Verify your email address
1. Remember your `<git-username>`!

In this example, `loris-install` is the `<git-username>`
[[img/Installing-Loris-After-Installing-Prerequisites/register.png]]

# Forking
1. [Log in](https://github.com/) to Github
1. Go to the [Loris repository](https://github.com/aces/Loris)
1. Look for the "Fork" button
1. Click it
1. Wait while it forks
1. Fork complete

The location of the "Fork" button:

[[img/Installing-Loris-After-Installing-Prerequisites/fork-location-zoomed.png]]

What it looks like while waiting:

[[img/Installing-Loris-After-Installing-Prerequisites/fork-wait.png]]

# Getting the Clone Link
1. Remember your `<git-username>`!
1. [Log in](https://github.com/) to Github
1. Go to `https://github.com/<git-username>/Loris`
1. Look for the "Clone or download" button
1. Click it
1. Look for the "Copy to clipboard" button
1. Click it
1. You now have the `<git-clone-url>`

In this example, I navigated to `https://github.com/loris-install/Loris`
[[img/Installing-Loris-After-Installing-Prerequisites/clone-location-zoomed.png]]

# Cloning

Make sure you're ssh'd as `<unix-user>`

1. Run `cd /var/www` (Or where your `apache2` is serving files from)
1. Run `cd <loris-directory>`
1. Run `git clone <git-clone-url>`
1. Wait while it clones
1. Clone complete

You should see something like this:

[[img/Installing-Loris-After-Installing-Prerequisites/clone.png]]


# Configuring Git Information

Make sure you're ssh'd as `<unix-user>`

1. Run `cd /var/www` (Or where your `apache2` is serving files from)
1. Run `cd <loris-directory>/Loris`
1. Run `git config --global user.name "<git-name>"`

# Adding `aces/Loris`

1. Run `cd /var/www` (Or where your `apache2` is serving files from)
1. Run `cd <loris-directory>/Loris`
1. Run `git remote add aces https://github.com/aces/Loris.git`
1. Run `git fetch aces`

[[img/Installing-Loris-After-Installing-Prerequisites/add-aces.png]]

# Running the Install Script

Make sure you're ssh'd as `<unix-user>`

1. Run `cd /var/www` (Or where your `apache2` is serving files from)
1. Run `cd <loris-directory>`
1. Run `cd Loris/tools`
1. Run `./install.sh`
1. Fill in your `<project-name>`
1. Determine if you want `install.sh` to configure apache2 for you
1. Key in `<unix-user>`'s password
1. Wait
1. Installation complete

In this example, `LorisInstall` is also the `<project-name>` for consistency. Your project name shouldn't differ too much from your `<loris-directory>`.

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

1. Figure out what the host name of your remote machine is
1. Open your internet browser
1. Navigate to `<loris-host-name>/installdb.php`
1. Fill in `<mysql-host-name>` (maybe `localhost`?)
1. Fill in `<mysql-admin-username>`
1. Fill in `<mysql-admin-password>`
1. Fill in `<mysql-database>`
1. If you're a summer student, chances are, your database will have already been created for you. So, check the **Use Existing Database** checkbox.
 1. Submit

[[img/Installing-Loris-After-Installing-Prerequisites/install-db-admin-zoomed-2.png]]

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

Filling in information:

[[img/Installing-Loris-After-Installing-Prerequisites/install-db-user-zoomed-2.png]]

Done!

[[img/Installing-Loris-After-Installing-Prerequisites/install-db-done-zoomed-2.png]]

# Logging In to the Loris Admin Panel

1. Open your internet browser
1. Navigate to `<loris-host-name>`
1. Fill in `<loris-admin-username>`
1. Fill in `<loris-admin-password>`
1. Log in
1. Maybe add your username and password to a password manager?

[[img/Installing-Loris-After-Installing-Prerequisites/log-in-zoomed-2.png]]
