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