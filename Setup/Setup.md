**[[HOME|Home]]** > **[[SETUP|Setup]]**

***

* [Before Starting](#Before-Starting)
* [Initial Setup and Configuration](#Initial-Setup-and-Configuration)
* [Updating your LORIS](#Updating-your-LORIS)
* [Useful-Resources](#Useful-Resources)

***
### Before starting

If you are installing LORIS, please see the [README](https://github.com/aces/Loris) and follow all Installation steps for the most recent [Release](https://github.com/aces/Loris/releases), as well as additional notes in this Wiki on [[how to run the install script|Install Script]] and set up Loris for different operating systems.  Then continue following the Setup and Configuration instructions below in this wiki to complete the setup of your Loris. 

[CentOS Install Readme](https://github.com/aces/Loris/wiki/CentOS-install-guide) 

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

Update your LORIS in a few steps: 
* Download the new [release codebase](https://github.com/aces/Loris/releases). Be careful of overwriting any [custom code modifications](Code-Customization) that you may have added - you'll want to merge these with the code updates. 
* Apply the MySQL release-upgrade patch found in the SQL/ directory.  Carefully note modifications to data columns and data type definitions
* Check your project/ directory for code that may be overriding the main Loris codebase - these files may need updating to work with the release codebase.  Note that as of 16.0 release, custom module support has changed
* Review all Release Notes for Existing Projects - follow the recommended steps, and note key changes tagged with [Caveat for Existing Projects](https://github.com/aces/Loris/pulls?q=is%3Apr+label%3A"Caveat+for+Existing+Projects"+is%3Amerged+milestone%3A16.0).
* If old template code continues to be sourced, clear your _smarty/templates_c_ directory where templates are cached (NB: clear smarty/templates_c/ but do _not_ clear smarty/templates/)

Note: If you are a developer used to working on the development branch, note that as of 15.10 the master branch is reserved for stable releases.  e.g. 17.1-dev is the next development branch after 17.0.*   We do not support the unstable pre-release development branch.

Upgrade Tips: It may help to update tables to utf8 character set:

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