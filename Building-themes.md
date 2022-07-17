#### Working example for new theme pak adapted from New Standard:

`matthew@paul:~/Repos/simutrans-extended/themes.src/newstandard$ /home/matthew/Repos/simutrans-extended/makeobj/makeobj-extended pak newstandard-convoydetail.pak newstandard.dat`

#### General case if only graphics files have been edited:

in `~/Repos/simutrans-extended/themes.src/<ORIGINAL-THEME-NAME>` run

`/home/matthew/Repos/simutrans-extended/makeobj/makeobj-extended pak newstandard-<MODIFIED-THEME-NAME>.pak newstandard.dat`

#### General case if using makeobj from branch?

in `~/Repos/simutrans-extended/themes.src/<ORIGINAL-THEME-NAME>` run

`/home/matthew/Repos/simutrans-extended/makeobj/makeobj-extended-<BRANCH-NAME-USED-FOR-MAKEOBJ> pak newstandard-<MODIFIED-THEME-NAME>.pak newstandard.dat`


If you want to edit a theme for immediate testing, copy and modify the .tab files in the game directory at /home/matthew/Simutrans-Extended/simutrans-extended/themes or wherever, not in the repo's `themes.src` directory. If I understand correctly, you do ***not*** need the .tab files in `themes.src` for compiling theme .paks.