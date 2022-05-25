[Created by Ivan Zahariev](https://blog.famzah.net/2018/04/24/find-the-repository-of-all-installed-packages-on-debian-or-ubuntu/)

* This script slowly produces a huge output because it lists every package. To list only those packages **not** from the official Ubuntu repositories, use `./find-repos.sh | grep -v "archive.ubuntu.com"`.
  * Assuming the script has been saved as `find-repos.sh` (and the execute bit set, of course)
  * Assuming that you are using official repos from `archive.ubuntu.com` and not a mirror (such as Hetzner's mirror)

```bash
#!/bin/bash
set -u
 
errors=0
 
for PKGNAME in $(dpkg -l|grep ^i|awk '{print $2}'); do
        INFO="$(apt-cache policy "$PKGNAME")"
        IVER="$(echo "$INFO" | grep Installed: | awk '{print $2}')"
        IPRIO="$(echo "$INFO" | fgrep "*** $IVER" | awk '{print $3}')"
        REPO="$(echo "$INFO" | fgrep -A1 "*** $IVER" | tail -n+2 | head -n1 | awk '{print $2 " " $3}')"
 
        echo "$PKGNAME repo=$REPO"
 
        if [ "$REPO" == '' ]; then
                errors=$(( $errors + 1 ))
                echo "ERROR: Unable to find the repo for package \"$PKGNAME\"" >&2
        fi
done
 
if [ "$errors" -ne 0 ]; then
        echo "ERROR: $errors errors encountered" >&2
        exit 1
else
        exit 0
fi
```