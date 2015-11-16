**[[HOME|Home]]** > **[[SETUP|Setup]]**

If you are installing LORIS, please see the [README](https://github.com/aces/Loris) and follow all Installation steps for the most recent [Release](https://github.com/aces/Loris/releases), as well as [[additional notes|Install Script]] on how to run the install script and set up Loris for different operating systems.  Then following the Setup and Configuration instructions below in this wiki. 

[CentOS Install Readme](https://github.com/aces/Loris/wiki/CentOS-install-guide) - **New for 15.10**

[Mac Install Readme](https://github.com/aces/Loris/blob/master/README.Mac.md) - Note **Mac OS X is no longer supported as of 15.10**

### Initial Setup and Configuration

Follow these steps to setup and customize your LORIS

1. [[Install Script|Install Script]]
2. [[Project Customization|Project Customization]]
3. [[Behavioural Database|Behavioural Database]]
4. [[Imaging Database|Imaging Database]]
5. [[LORIS Modules|LORIS Modules]]
6. [[Data Querying Tool|Data Querying Tool]]
7. [[Backups|Backups]]
8. [[Security: Enabling SSL|Security: Enabling SSL]]
9. [[Enable Mail Server|Enable-mail-server]]

### Updating your LORIS

We recommend upgrading to the **most recent [LORIS release](https://github.com/aces/Loris/releases)**.  

Update your LORIS by pulling the release code and applying the MySQL patch associated with that release in the SQL/ directory.  Carefully note modifications to data columns and data type definitions, and recent merges tagged with [Caveat for Existing Projects](https://github.com/aces/Loris/pulls?q=is%3Apr+label%3A"Caveat+for+Existing+Projects"+is%3Aclosed+milestone%3A15.10). Also be sure to consult the most recent Release Notes.  Composer must be installed as of release 15.04.

If you are used to upgrading to the latest code in the Development branch, we _no longer recommend_ this practice as of release 14.12.  If you are a developer used to working on the development branch, note that as of 15.10 the master branch is reserved for stable releases.  e.g. 16.04-dev is the next development branch. 

It may help to update tables to utf8 character set:

```sql
ALTER TABLE users CONVERT TO CHARACTER SET utf8;
```

#### Updating User Permissions
Re-grant the administrative user all available permissions:

```sql
INSERT IGNORE INTO `user_perm_rel` (userID, permID) SELECT DISTINCT 1, permID FROM permissions;
```

### Useful Resources

- [[LORIS scripts in the tools/ directory|LORIS scripts in the tools/ directory]]
- [[Instrument Coding Guide|Instrument Coding Guide]]
- [[Upgrading from Ubuntu 12.04 to 14.04|Upgrading from Ubuntu 12.04 to 14.04]]