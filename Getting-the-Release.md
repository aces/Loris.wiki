# Getting the Release URL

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

# Return to Installing Loris
[Click here to continue](https://github.com/aces/Loris/wiki/Installing-Loris#running-the-install-script)
