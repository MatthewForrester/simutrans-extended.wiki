### Compile makeobject

```make makeobj-extended -j4```

### *make* has a fatal error because it lacks dependencies

See step 4 of [my compilation guide](https://forum.simutrans.com/index.php/topic,19477.0.html)

### Start a fresh game

```bash
(/home/simutrans/simutrans-extended/simutrans-extended-cli -log -debug 2 -server 13353 -lang en -load savegame.sve &)
```


### Start a fresh game as user *simutrans*?

Not convinced this actually works, and unclear how to make the terminal disown this process
```bash
sudo -u simutrans /home/simutrans/simutrans-extended/simutrans-extended-cli -log -debug 2 -server 13353 -lang en -load savegame.sve
```

### Transfer files

Use the bookmark in KDE Dolphin (as described [here](https://askubuntu.com/a/1283937/1007001) except use `ssh` [Dolphin's name for the secure `sftp` protocol] instead of insecure `ftp`).