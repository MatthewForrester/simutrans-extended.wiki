This page documents the Simutrans Makefile. It starts from first principles because I have only just learned most of this myself, so it may be helpful to correct errors in my understanding.

# What is a Makefile and why is it needed?

The Simutrans source code is turned into a playable executable by special programs called a compiler and a linker. For the time being, we will just call them a compiler.

If you use Microsoft Windows and do things the Microsoft way, then your source code editing, compilation, and linking is all done within Microsoft Visual Studio. In theory, it's as simple as clicking 'Compile'. Visual Studio already has your source code, it assumes that your executable will be used in Windows, and it knows exactly how Windows works. It's all very straightforward. (Of course, in practice, it's not straightforward at all, but this [straw man](https://www.oxfordlearnersdictionaries.com/definition/english/straw-man?q=straw+man) is a useful contrast with what follows). 

The Unix philosophy is 'one tool does one job' so the multiple roles performed by Visual Studio are split between multiple programs. In the Linux world, the standard compilers have traditionally been provided by the GNU project (hence the term 'GNU/Linux'). As Simutrans is a C++ program it requires GNU's C++ compiler (_g++_), its C compiler (_gcc_), and its linker; like most people we will refer to all three parts working together as GCC.

In contrast to Visual Studio, GCC does not know where your source code is. It also does not know where you want your executable to be used: you can use GCC to compile Simutrans for Linux, MacOS, Windows, and other more exotic platforms too. And it has limited information about those platforms and indeed about the platform that it is running on itself. So we can't just ask GCC to compile Simutrans. We must use a program called _make_ to supply GCC with the information that it needs.

This make sense according to Unix philosophy: GCC's job is compilation and _make_'s job is giving GCC the information is needs. But it just pushes the problem back a level, because _make_ doesn't have that information either! 

It is possible to provide that information by running _make_ with a long series of parameters. In practice, this is only done for parameters that are specific to my particular computer, rather than the platform. For example, I often build Simutrans using this command:

!["make -j2 2>20201011.log" at the command line](http://i.imgur.com/I6nB1Pa.png)

The fact that I am running the command in `/mnt/garden/Git simutrans-extended` tells _make_ that the Simutrans source code is that directory; I am probably the only person in the world who 'grows' Simutrans in a garden! The parameter `-j2` tells _make_ to compile Simutrans using two CPU cores, because this speeds up the process but leaves other cores for playing MP3s; your computer probably has more cores than mine. And `2>20201011.log` tells _make_ to record any error messages in that file. So these are all parameters that are somewhat personal to me.

But a lot of the information that _make_ needs is going to be the same for everybody who (for example) compiles Simutrans for MacOS, so instead of typing in all the parameters every time, they can be stored in a _Makefile_ (the Simutrans project requires the capital _M_ for historical reasons). The _Makefile_ gives _make_ the essential information about the different platforms that Simutrans can be run on as well as some information about the platform that _make_ is itself running on. The people who created Makefiles use the helpful analogy of a cookbook with different recipes. The ingredients (source code) are the same, but the results are different depending on how you cook (compile and link) them.

But the _Makefile_ on its own is not enough, because _make_ still doesn't know which of those platforms you want this particular executable to run on: the '**target**' platform. 

