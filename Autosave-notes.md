# Autosave and silent parameters in save() wrapper

```c++
const loadsave_t::mode_t mode = autosave ? loadsave_t::autosave_mode : loadsave_t::save_mode;
	const int level = autosave ? loadsave_t::autosave_level : loadsave_t::save_level;
	loadsave_t::file_status_t status = file.wr_open( savename.c_str(), mode, level, env_t::objfilename.c_str(), version_str, ex_version_str, ex_revision_str );
```

The `mode` is the algorithm used for compression (zip, zstd, etc.). 