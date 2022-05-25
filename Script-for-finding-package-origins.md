[Created by Ivan Zahariev](https://blog.famzah.net/2018/04/24/find-the-repository-of-all-installed-packages-on-debian-or-ubuntu/)

```bash
`#!/bin/bash`
`set -u`
 
`errors=0`
 
`for PKGNAME in $(dpkg -l|grep ^i|awk '{print }'); do`
        `INFO="$(apt-cache policy "$PKGNAME")"`
        `IVER="$(echo "$INFO" | grep Installed: | awk '{print }')"`
        `IPRIO="$(echo "$INFO" | fgrep "*** $IVER" | awk '{print }')"`
        `REPO="$(echo "$INFO" | fgrep -A1 "*** $IVER" | tail -n+2 | head -n1 | awk '{print  " " }')"`
 
        `echo "$PKGNAME repo=$REPO"`
 
        `if [ "$REPO" == '' ]; then`
                `errors=$(( $errors + 1 ))`
                `echo "ERROR: Unable to find the repo for package \"$PKGNAME\"" >&2`
        `fi`
`done`
 
`if [ "$errors" -ne 0 ]; then`
        `echo "ERROR: $errors errors encountered" >&2`
        `exit 1`
`else`
        `exit 0`
`fi`