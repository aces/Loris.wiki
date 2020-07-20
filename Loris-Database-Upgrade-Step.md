It is recommended to do a backup of the Database before upgrading the database schemas. If you have installed a previous version of LORIS, you can upgrade LORIS to the latest in the following ways:

Using Git command checkout the latest version of Loris.
git checkout <loris-repo>/<loris-branch>

**-- Manual upgrade(optional)**: Run upgrade.sql files in /var/www/$projectname/SQL/Release_patches/ directory in your database. 

**-- Automatic upgrade(optional)**: Run the upgrade script in /var/www/$projectname/tools/ directory. Ex. php loris_db_upgrade.php 21.0

cd /var/www/$projectname/tools/
php loris_db_upgrade.php $release_version