This page documents the Simutrans Makefile. It starts from first principles because I have only just learned most of this myself, so it may be helpful to correct errors in my understanding.

# What is a Makefile and why is it needed?

The Simutrans source code is turned into a playable executable by special programs called a compiler and a linker. For the time being, we will just call them a compiler.

If you use Microsoft Windows and do things the Microsoft way, then your source code editing, compilation, and linking is all done within Microsoft Visual Studio. In theory, it's as simple as pressing 'Compile'. Visual Studio already has your source code, it assumes that your executable will be used in Windows, and it knows exactly how Windows works. It's all very straightforward. (Of course, in practice, it's not straightforward at all, but this [straw man](https://www.oxfordlearnersdictionaries.com/definition/english/straw-man?q=straw+man) is a useful contrast with what follows). 