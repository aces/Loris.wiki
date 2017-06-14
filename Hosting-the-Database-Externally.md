# MySQL Administrator Account

1. Figure out the `<mysql-host-name>` (maybe `localhost`?)
1. Create a `<mysql-database>` for Loris (Optional)
1. The `<mysql-admin-username>` should have **ALL** privileges granted on `<mysql-database>` (Or all privileges on the entire MySQL server, like `root`)
1. Don't forget your `<mysql-admin-password>`!

# MySQL User Account

1. The `<mysql-user-username>` should have `SELECT, INSERT, UPDATE, DELETE, CREATE, DROP, REFERENCES, CREATE TEMPORARY TABLES, LOCK TABLES` granted on `<mysql-database>.*`
1. Don't forget your `<mysql-user-password>`!

# Return to Installing Loris
[Click here to continue](https://github.com/aces/Loris/wiki/Installing-Loris#installing-the-database-1-of-2)
