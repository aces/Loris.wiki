# LORIS 17.1

## Ubuntu 16.04

Quick installation steps may be found [here](https://github.com/aces/Loris/wiki/Installing-Loris-in-Brief) for Ubuntu 16.04.

In-depth installation steps may be found [here](https://github.com/aces/Loris/wiki/Installing-Loris-in-Depth) for Ubuntu 16.04.

## Ubuntu 14.04

At the time of this writing, June 20' 2017, there aren't updated instructions for Ubuntu 14.04. You may do the following for Ubuntu 14.04:

+ View Ubuntu 16.04 instructions and adapt for Ubuntu 14.04 (recommended)

### Caveat for 14.04

<!-- Copied from README.md on June 20' 2017 -->

Apache config files will be installed as `*.conf`, per Ubuntu 14.04. If running an earlier version of Ubuntu, rename these files, then run the following commands. After, restart Apache.

```
sudo a2dissite default
sudo a2ensite $projectname
```

## CentOS

At the time of this writing, June 20' 2017, there aren't updated instructions for CentOS. You may do the following for CentOS:

+ View Ubuntu 16.04 instructions and adapt for CentOS (recommended)
+ View the [older instructions](https://github.com/aces/Loris/wiki/CentOS-install-guide) for CentOS and adapt it for newer releases

## Mac OS X

Mac OS X is no longer supported as of LORIS 15.10. You may do the following for Mac OS X

+ View Ubuntu 16.04 instructions and adapt for Max OS X (recommended)
+ View the [older instructions](https://github.com/aces/Loris/blob/master/README.Mac.md) for Mac OS X and adapt it for newer releases

-----
<!--

> To future maintainers of this documentation, please add CentOS installation instructions. It would be nice to have both the long ([here](https://github.com/aces/Loris/wiki/Installing-Loris-in-Depth)) and short ([here](https://github.com/aces/Loris/wiki/Installing-Loris-in-Brief)) versions.


Name the brief version `Installing-Loris-in-Brief-<release-version>-<os-version-here>`
Name the in-depth version `Installing-Loris-in-Depth-<release-version>-<os-version-here>`

I didn't do it right for Ubuntu 16.04. I would not mind if someone else fixed that mistake. I preserved the naming because I didn't want to delete a URL that someone else might have bookmarked.

So, for Loris 17.1, CentOS 5, please name it something like,
`Installing-Loris-in-Brief-17.1-CentOS-5`

-->
