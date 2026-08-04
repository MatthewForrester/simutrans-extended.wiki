Not strictly Simutrans-related, but it's convenient for me to put these here so I can read this across different installations/servers.

***

### File operations

#### Compress a directory to a gzipped tarball

`tar czf name_of_archive_file.tar.gz name_of_directory_to_tar`

For whole of current directory, use `*` as the `name_of_directory_to_tar`.

NB: This is single-threaded.

#### Decompress a file/directory from a tarball

`tar xvf filename.tar`

(or use Dolphin)

#### Create a softlink

```ln -s path/to/target path/to/redirect```

#### Find file by name in present working directory and subdirectories

```find . -name example.txt```

```find . -name *.txt```
that didn't actually work when tested, but this seems to:
```find . -name "*.txt"```

#### Find smallest files in present working directory

```find "$(pwd -P)" -maxdepth 3 -iname "*.blend" -type f -printf "%s %p\0" | sort -z -n | head -z -n 6 | cut -z -d ' ' -f 2- | tr '\0' '\n'```

#### Find text files and search them using grep

```find ./ -type f -name  "*.txt" -exec grep 'example' {} \;```


#### Find the 5 most recently modified files in the current directory, recursively 

```find . -type f -printf '%T@ %p\n' | sort -k1,1nr | head -5```

([source](https://askubuntu.com/a/684241)

****
### ImageMagick

These commands [apply in ImageMagick 6.x](https://legacy.imagemagick.org/script/convert.php) (Ubuntu up to at least 23.10). The core command seems to change to `magick` [in ImageMagick 7](https://imagemagick.org/script/convert.php), if that's ever downstreamed.

#### Convert image file format

```convert example.jpg example.png```

#### Convert image file format and resize

```convert example.jpg -resize 50% example.png```

#### List all image formats supported by current installation

6.x: `identify -list format`<br>
7.x: `magick identify -list format`

***

### Java

#### See all of the Java versions that are installed

`sudo update-alternatives --display java`

#### See the current default Java version

`java -version`

#### Switch between (default?) Java versions

[not tested!!]
`sudo update-alternatives --config java`

#### Find the default version of Java from the Ubuntu repos

`apt-cache depends default-jdk`

(From Debian documentation)


***

### KDE Baloo

#### See whether Baloo is running

`balooctl status`

#### See what Baloo is doing

`balooctl monitor`

#### See Baloo's to-do list

`while true; do balooctl status | sed '3q;d'; sleep 60; done`

[Source](https://www.reddit.com/r/kde/comments/9yhtq7/command_to_see_what_baloo_is_currently_indexing/)

***

###KDE Dolphin

####Add a Dolphin Service Menu

Drop the `.desktop` file in `/home/<USERNAME>/.local/share/kio/servicemenus/`?

***

### Kernel

#### Check currently running kernel

`uname -mrs`

#### List all kernels installed (or installable?) by this distro

`dpkg --list | grep linux-image`

I think kernels labelled `ii` are installed and those labelled `rc` can be installed, but see the next command to check.

#### List kernels of this distro available to Grub

`ls -1 /boot/vm*`

(Not totally sure if I have described correctly what this shows)

#### Remove old kernels because GRUB has run out of space

`sudo apt autoremove` :wink: 

***


### Networks and Security

[Source](https://www.digitalocean.com/community/tutorials/how-to-set-up-a-firewall-with-ufw-on-ubuntu-18-04)

#### Check status of ufw

`sudo ufw status verbose`

#### Close a particular port with ufw

1. `sudo ufw status numbered`
2. Find the number (in square brackets) of the rule that you want to remove, e.g. rule 3
3. If connected to a server by SSH, check that you have left a port open for that connection!
4. `sudo ufw delete 3` or whatever the appropriate number is

#### Open a particular port (e.g. 22) with ufw

`sudo ufw allow 22`

Then enable ufw if not already done

#### Register SSH applications with ufw

`sudo ufw allow ssh`

Then enable ufw if not already done

#### Enable ufw

1. If connected to a server by SSH, check that you have left a port open for that connection using `sudo ufw show added`!
2. `sudo ufw enable`

#### Stop this server sending messages to a particular port of a particular IP

`sudo ufw deny out to 69.30.214.166 port 8080`

Currently accurate for list.extended.simutrans.org and Simutrans default port, but of course either could change


***


### Packages, PPAs, and Repositories

#### Add a PPA

`sudo add-apt-repository ppa:<owner>/<package>`

Remember that ***anything uploaded by the PPA owner has root access to the system***.

#### Check the status of Unattended Upgrades

`sudo systemctl status unattended-upgrades.service`

`systemctl list-timers apt-daily.timer --all`

#### Warn all terminal users that the system is about to reboot

`echo "I'm about to restart" |wall`

#### Check whether a package is installed (repositories/PPAs)

`apt list <PACKAGENAME> --installed`

 The response `Listing... done` means that it is NOT installed. Any installations will be listed below that.

#### Check whether a package is installed and by what (repositories, PPAs, Flatpaks, Snaps)

~~Replace <app-name> is the following line the with package name(s):~~
`( echo -e "\033[1m\033[4m\033[34mSnap packages:\033[0m"; snap list | grep -v Name | awk '{print "  "$1}'; echo ""; echo -e "\033[1m\033[4m\033[34mFlatpak packages:\033[0m"; flatpak list | grep -v Application | awk '{print "  "$1}'; echo ""; echo -e "\033[1m\033[4m\033[34mNative packages:\033[0m"; dpkg -l | grep -v "^ii" | grep -v "^rc" | awk '{print "  "$2}' ) | grep -i --color=always <app-name> || echo -e "\033[1m\033[31mNo results found.\033[0m"`

~~[Source](https://askubuntu.com/a/1459493/1007001)~~

Doesn't work, always returns "No results found"

#### List all installed packages

`apt list --installed` or `dpkg -l

`flatpak list`

`snap list`

#### List all installed PPAs

`apt-cache policy | grep http | awk '{print $2 $3}' | sort -u`

In a hurry, `apt-cache policy` without parameters will produce a badly-formatted list.

#### List all packages manually installed from .debs or similar

~~ubuntu-security-status --unavailable~~

`pro security-status --unavailable`

#### List all packages from PPA/third party repos

~~ubuntu-security-status --thirdparty~~

`pro security-status --thirdparty`

#### List a package's dependencies and check whether they are installed

(Install `apt-rdepends` package if necessary)

`apt-rdepends -p <PACKAGENAME>`

#### List other packages which are dependent on this one ("reverse dependencies")

`apt-rdepends -p -r <PACKAGENAME>`

#### List the repos/PPAs from which packages were installed

[Use this script](Script-for-finding-package-origins)

***

### Transfer files across the Internet

#### Transfer files using KDE Dolphin to server 12.34.56.67 on that server's port 12345 as server user joebloggs

In the location bar, type `fish://joebloggs@12.34.56.78:12345`

NB: There is [a bug](https://bugs.kde.org/show_bug.cgi?id=296526) that means sftp transfers in Dolphin are very slow. It's not clear whether this also affects the completely separate FISH protocol.

#### Start sftp session to server 12.34.56.67 on that server's port 12345

`sftp -P 12345 12.34.56.78`

#### Get files from the remote server

`get remote-path` and then optionally `local-path`

To resume large, interrupted transfers use `-a` (may cause corruption)

#### Send files to the remote server

`put local-path` and then optionally `remote-path`

To recursively copy directories use `-r` (ignores symbolic links)

#### Routine OS commands that sftp applies on the remote server

`cd`, `chmod mode path`, `chmod own path` where `own` is the numeric UID, `ls` including `-l`and for UID/GID info `-n`, `mkdir`, `pwd`, `rename oldpath newpath`, `rm`, `rmdir`

#### Routine OS commands that sftp applies on the local client

`lcd`, `lls` `lmkdir`, `lpwd`

To run other commands locally, use `!`, for example `!chown`

#### Quit sftp

`bye`, `exit`, `quit`

***

### Upgrades and Migrations

#### Remove packages from PPAs (example here is Kisak-mesa):

This only works for PPAs (and repos?) that are still listed in the system. If you remove the PPA, then you can no longer remove the package.

* Close as many running packages as possible
* List all current PPAs using `apt-cache policy | grep http | awk '{print $2 $3}' | sort -u`
* `sudo apt install ppa-purge`
* `sudo ppa-purge ppa:kisak/kisak-mesa`

Note 1: Using ppa-purge with Ubuntu derivatives needs to include -d <based_on_name> to work safely. For example, Linux Mint 20 is based on Ubuntu Focal, so that would make it: `sudo ppa-purge -d focal ppa:kisak/kisak-mesa`. But I don't think this would apply to Kubuntu.

Note 2: Ubuntu has moved to a new format for registering APT repositories from 24.04 LTS Noble Numbat. It uses `.sources` files instead of `.list` files. There are suggestions that this will mean `ppa-purge` will stop working on ~24.04 onwards. BTW external repos (e.g. Syncthing) still seem to use `.list` and of course `ppa-purge` can't remove them anyway.

#### Upgrading to a new Ubuntu version
* Back up all my data and configs!!!
* Check I have several *gigabytes* of free space in `/`
* If using a server, checking terminal logging is working correctly
* Routine `sudo apt update` and `sudo apt upgrade`
* `sudo apt dist-upgrade` and check packages due for autoremoval
* `sudo apt autoremove`
* Remove PPAs (see above), especially any Mesa PPA on Desktop
* Repeat steps above to reconfigure packages after removing PPAs
* Have you backed up everything?
* In Kubuntu, check with `dpkg -l` that `ubuntu-release-upgrader-qt` is installed.
* Check in `/etc/update-manager/release-upgrades` that `Prompt=lts` for LTS upgrade path
* If SSHing into a server, open the firewall for port 1022 using `ufw`
* `sudo do-release-upgrade`
  - On Kubuntu, recommended to use `-m desktop` to ensure upgrade to Desktop
  - If that fails because the package is missing, `sudo apt install update-manager-core`
  - If that fails because this version isn't available yet (e.g. LTS has not yet reached .1), then `sudo do-release-upgrade -d`
* Answer questions and resolve conflicts (allow at least half an hour)
  - If asked whether to change `/etc/ssh/ssh_config` and `/etc/ssh/sshd_config`, keep the existing files
  - If asked whether to change `/boot/grub/menu.lst`, [you must accept the new version](https://ubuntu.com/server/docs/upgrade-introduction)
* Reboot
* Check version with `cat /etc/lsb-release`
* Check kernel with `uname -r`
* Routine `sudo apt update` and `sudo apt upgrade` (shouldn't be anything but who knows?)
* If SSHing, close port 1022 using `ufw`

#### 20.04 Focal Fossa and 21.10 Impish to 22.04 Jammy 

* [Release notes](https://discourse.ubuntu.com/t/jammy-jellyfish-release-notes/24668)
* [The backend underneath `ufw` is changing](https://bugs.launchpad.net/ubuntu/+source/ufw/+bug/1968608). Check that everything is playing nicely together after migration and that the upgrader begins using `/usr/sbin/iptables-nft` to provide `/usr/sbin/iptables`.

#### 22.04 Jammy to 22.04 Noble

* Notes are in PC-Changelog-Kubuntu-21.10 as they don't need to be on the Internet.

***

### Users, groups, and ACL

#### Change the user or group ownership of everything in a directory, recursively

`sudo chown -R Username:Groupname Directory` [source](https://unix.stackexchange.com/questions/222231/how-to-properly-recursively-chown-files-including-hidden-dirs)


* E.g.`sudo chown -R matthew:simutrans /home/simutrans/simutrans-extended`
* **Do not use with ./ because of the risk of accidentally changing / ownership, which will break the system**
* This will change hidden files and directories too, which may or may not be desirable in Git repos.

#### List all users

`cat /etc/passwd`
