I am trying to compile Simutrans-Extended in MSYS2/mingw64 with **make** (without using CMake).

The program compiles and runs, but crashes. I would appreciate knowing whether my diagnosis of the problem is correct. 

**Trace and logfile**

DrMinGW gives the following trace from a level 1 debug build:
![DrMinGW says: "Simutrans-Extended-uoM-debug1.exe!path_explorer_threaded  [D:/msys64/home/Admin/simutrans-extended/simworld.cc @ 2006]"](https://i.imgur.com/MiIoLqs.png)

The final lines in simu.log seem irrelevant, except that they suggest the default savefile has been loaded and has begun to run.
![simu.log: Message: simline_t::register_stops():	4 schedule entries in schedule 000001472c892ca0](https://i.imgur.com/f7eimaY.png)

**Analysis of trace**

So it appears that the crash occurs when the Path Explorer begins to create new threads. Simutrans' **pthread_create_wrapper** function is calling msvcrt.dll's **callthreadstartex** function. My understanding is that msvcrt.dll is the correct C++ library for mingw64 builds, *except* for threading, because it uses a different set of functions (Win32 threads) to Simutrans (which wants POSIX threads). So Extended is distributed with pthreadsGC2.dll and we want the Simutrans executable to call the functions there. But it is apparently still calling msvcrt.dll.

Multithreading is enabled for this built, because **configure.default** includes this line:
`MULTI_THREAD = 1 # Enable multithreading`

That line should tell **make** to use pthreads, because the Simutrans-Extended **Makefile** includes this section:
```Makefile
ifneq ($(MULTI_THREAD),)
  ifeq ($(shell expr $(MULTI_THREAD) \>= 1), 1)
    CFLAGS += -DMULTI_THREAD
    ifeq ($(OSTYPE),mingw32 mingw64)
#use lpthreadGC2d for debug alternatively
#		Disabled, as this does not work for cross-compiling
#      LDFLAGS += -lpthreadGC2
	   LDFLAGS += -lpthread
    else
      ifneq ($(OSTYPE),haiku)
        LDFLAGS += -lpthread
      endif
    endif
  endif
endif
```

That appears to tell the linker (LD) to link to **pthread**, not msvcrt. But it seems that it isn't happening.