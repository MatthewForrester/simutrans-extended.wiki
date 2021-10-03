I am trying to compile Simutrans-Extended in MSYS2/mingw64 (without using CMake).

The program compiles and runs, but crashes. I would appreciate knowing whether my diagnosis of the problem is correct. 

DrMinGW gives the following trace:
![DrMinGW says: "Simutrans-Extended-uoM-debug1.exe!path_explorer_threaded  [D:/msys64/home/Admin/simutrans-extended/simworld.cc @ 2006]"](https://i.imgur.com/MiIoLqs.png)

The final lines in simu.log seem irrelevant, except that they suggest the default savefile has been loaded and has begun to run.
![simu.log: Message: simline_t::register_stops():	4 schedule entries in schedule 000001472c892ca0](https://i.imgur.com/f7eimaY.png)