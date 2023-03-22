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
