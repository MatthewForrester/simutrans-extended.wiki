# TODO

Run a watchpoint check on where the autosave_every_X_minutes from personal simuconf.tab is being read (or not) and overwritten.

# Simuconf loading observations

In GDB, I set a breakpoint at settings.cc:2387, which is where `parse_simuconf()` begins to read Autosave settings.

The first break was in a call from simmain():L631 and `path_to_simuconf` was `config/simuconf.tab`, so this appears to be the program simuconf.

The second break was in a call from  simu_main():L995, via parse_simuconf():824 in settings.h. The latter function is described as "init without screen parameters ...". The former function is described as "now find the pak specific tab file ...", but `path_to_simuconf` was still `config/simuconf.tab`! 

It didn't seem to read my personal simuconf.tab at all.

Running `p env_t::objfilename` returned `$8 = "pak128.britain-ex/"`, the correct pakset directory.

Running `p env_t::user_dir` returned `$9 = 0x555555fb8360 <dr_query_homedir()::buffer> "/home/matthew/simutrans/"`. This isn't the user directory I was expecting. My `simuconf.tab` is a /config/ subdirectory. So that's the issue.

Moving my personal `simuconf.tab` to the right place means that the game now reads `show_month` correctly to give me 64-second months and `show_station_statistics = 1` seems to work too. But `autosave_every_X_minutes = 2`, `warn_X_seconds_before_autosave = 30`, and `station_label_style = 1` aren't doing anything. The latter is a separate issue but it's worth bearing in mind in case it's somehow messing up parse_simuconf() in general.

# Autosave and silent parameters in save() wrapper

```c++
const loadsave_t::mode_t mode = autosave ? loadsave_t::autosave_mode : loadsave_t::save_mode;
	const int level = autosave ? loadsave_t::autosave_level : loadsave_t::save_level;
	loadsave_t::file_status_t status = file.wr_open( savename.c_str(), mode, level, env_t::objfilename.c_str(), version_str, ex_version_str, ex_revision_str );
```

The `mode` is the algorithm used for compression (zip, zstd, etc.). 