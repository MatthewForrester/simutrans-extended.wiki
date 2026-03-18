# gdb

#### Attach to running process

```bash
$ sudo gdb -p <PID>
```
where \<PID\> is the Simutrans process

#### Start programme with parameters

```bash
gdb -ex=r --args ./simutrans-extended-debug -nomidi -log -debug 5
```

#### Load a program into gdb without running it

```
(gdb) file <FILENAME>
```

Useful for setting breakpoints before the program runs (with `r`).

If you want to run the program with parameters, you must first use

`(gdb) set args <PARAMETERS>`

The format of <PARAMETERS> (my terminology) is not specified in the GDB manual

#### Jump to a frame, including parameters

e.g. for frame 5

```
(gdb) f 5
```

#### Get a frame's variables

```
(gdb) info local
```

Do not run `info variables`; it will spend minutes fetching useless variables from system libraries.

#### Print a particular variable

(Not really tested), but if the the frame has variable `count`

```
(gdb) p count
```

#### Set a breakpoint at function entry

(Use Ctrl+C in the gdb terminal to stop Simutrans after loading pakset, savegame etc.)

`(gdb) break <FUNCTION-SIGNATURE>` or `b <FUNCTION-SIGNATURE` or `break <FILENAME>:<FUNCTION-NAME>`

NB: In <FUNCTION-SIGNATURE>, use the parameter types (not the parameter names) to distinguish them, e.g. `b enlarge_city(ribi_t::ribi)`. If the type is a pointer, include the *.

#### Set a breakpoint by filenumber and line

`(gdb) break <FILENAME>:<LINENUMBER>` or `b <FILENAME>:<LINENUMBER>` 

#### List breakpoints

`(gdb) info break` or `info breakpoints`

#### Continue execution after breakpoint

`(gdb) continue` or `c`

#### Continue execution line by line after breakpoint

`(gdb) step` or `s`

(Strange things may happen in non-debug versions)

#### Stop gdb printing static variable garbage

`(gdb) set print static-members off` and/or `(gdb) (gdb) set print static off`

#### Set a conditional breakpoint

```
(gdb) condition <BREAKPOINT-NUMBER> <EXPRESSION-IN-C++>
```

To cancel it, use `(gdb) condition <BREAKPOINT-NUMBER>`

#### Delete individual breakpoint

`(gdb) clear <FUNCTION-NAME` and the other location variations as above

#### Delete or disable all breakpoints

`(gdb) delete` or `disable`

#### Watch a variable for changes

`(gdb) watch <VARIABLE>`

Class specifiers are often needed; failing that try a backtrace and frame switch (`f`). 

GDB will very often refuse to watch because it thinks a variable is a constant. In this case, get the memory address by `(gdb) p &<VARIABLE>` and then watch the memory address with `(gdb) watch *0x123456`; note that the pointer asterisk is obligatory.

I can have up to four hardware watchpoints of 1 byte each. Software watchpoints are ~1/5000 of the speed and ?presumably unusable for Simutrans. GDB watches (non-static?) member variables by watching the whole project, which uses up at least 2 of the 4 watchpoint bytes, so try deleting unnecessary watchpoints or running with the `-l` parameter.

Watchpoints can't be usefully set between loading the file and running the program.

#### Delete a watchpoint

`(gdb) delete <NUMBER>` e.g. `(gdb) delete 1`


# Terminal output

#### Send terminal output to a file

```bash
program > filename.log
```

#### Send terminal output (including stderr) to a file

```bash
program &> filename.log
```

#### Send terminal output (including stderr) to a file and the terminal 

```bash
program 2>&1 | tee filename.log
```

However, this loses the colour information from the terminal. ChatGPT thought this could be fixed by using 

```bash
[UNCHECKED!] script -q -c "program" filename.log
```
but I haven't checked this yet.