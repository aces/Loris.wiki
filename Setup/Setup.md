**[[HOME|Home]]** > **[[SETUP|Setup]]**

If you are installing LORIS, please see the [README](https://github.com/aces/Loris) and follow all Installation steps. [(Mac Install Guide here.)](https://github.com/aces/Loris/blob/master/INSTALL.Mac.md) 

### Initial Setup and Configuration

Follow these steps to setup and customize your LORIS

1. [[Project Customization|Project Customization]]
2. [[Behavioural Database|Behavioural Database]]
3. [[Imaging Database|Imaging Database]]
4. [[Modules and LORIS Extensions|Modules and LORIS Extensions]]
5. [[Data Querying Tool|Data Querying Tool]]
6. [[Backups|Backups]]
7. [[Security: Enabling SSL|Security: Enabling SSL]]
8. [[Enable Mail Server|Enable-mail-server]]

### Updating your LORIS

To upgrade LORIS to the latest version, pull the latest code from GitHub and then update your table schema by applying any new MySQL patches, otherwise some features may break.  Patches are contained under the SQL/ directory of the Loris repository and must be run in order from oldest merged to most recent -- beginning in the SQL/Archive/... subdirectories for patches predating the most recent release. Carefully note modifications to data columns and data type definitions. Also be sure to consult the most recent Release Notes.

It may help to update tables to utf8 character set, and re-grant the administrative user all available permissions:

```sql
ALTER TABLE users CONVERT TO CHARACTER SET utf8;
INSERT IGNORE INTO `user_perm_rel` (userID, permID) SELECT DISTINCT 1, permID FROM permissions;
```

### Useful Resources

- [[LORIS scripts in the tools/ directory|LORIS scripts in the tools/ directory]]
- [[Instrument Coding Guide|Instrument Coding Guide]]
- [[Upgrading from Ubuntu 12.04 to 14.04|Upgrading from Ubuntu 12.04 to 14.04]]