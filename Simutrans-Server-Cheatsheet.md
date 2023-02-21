### *make* has a fatal error because it lacks *bzlib.h* or *zstd.h*

```bash
$ sudo apt install libarchive-dev
$ sudo apt install libzstd-dev
```

### Start a fresh game

```bash
$ /home/simutrans/simutrans-extended/simutrans-extended-cli -log 5 -debug 5 -server 13353 -lang en -load savegame.sve
```

### Transfer files

Use the bookmark in KDE Dolphin (as described [here](https://askubuntu.com/a/1283937/1007001) except use `ssh` [Dolphin's name for the secure `sftp` protocol] instead of insecure `ftp`).