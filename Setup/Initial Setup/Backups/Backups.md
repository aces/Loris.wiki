**[[HOME|Home]]** > **[[SETUP|Setup]]** > **[[BACKUPS|Backups]]**

Database backups are imperative and can be set up using an rsync cronjob on a mysqldump command.

```bash
mysqldump --user=USER --host=DBHOST --port=3306 --password=PASSWORD DBNAME > /home/lorisadmin/ProdDump/`date +%Y-%m-%d.sql`;
```