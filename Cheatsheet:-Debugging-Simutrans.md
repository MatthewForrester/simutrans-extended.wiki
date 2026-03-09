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

#### Jump to a frame, including parameters

e.g. for frame 5

```
(gdb) f 5
```

#### Get a frame's variables

```
(gdb) local variables
```

#### Print a particular variable

(Not really tested), but if the the frame has variable `count`

```
(gdb) p count
```

Do not run `info variables`; it will spend minutes fetching useless variables from system libraries.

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