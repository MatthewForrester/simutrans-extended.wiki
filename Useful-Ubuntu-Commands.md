Not strictly Simutrans-related, but it's convenient for me to put these here so I can read this across different installations/servers.

### Packages, PPAs and Repositories

#### Check whether a package is installed
`apt list <PACKAGENAME> --installed`

 The response `Listing... done` means that it is NOT installed. Any installations will be listed below that.

#### List all installed packages

`apt list --installed`

#### List all installed PPAs

`apt-cache policy | grep http | awk '{print $2 $3}' | sort -u`

In a hurry, `apt-cache policy` without parameters will produce a badly-formatted list.

### Upgrades and Migrations

#### Upgrading to a new Ubuntu version
* Back up all my data and configs!!!
* Routine `sudo apt update` and `sudo apt upgrade`
* `sudo apt dist-upgrade` and check packages due for autoremoval
* `sudo apt autoremove`
* `Remove PPAs (how?) and repeat steps above
* Have you backed up everything?
* `sudo do-release-upgrade`