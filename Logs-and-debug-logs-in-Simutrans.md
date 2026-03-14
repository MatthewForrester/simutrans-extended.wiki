## Basic log entries

Entries take the format
```c++
dbg->level(const char *who, const char *format, ...);
```
#### 'level'

Possibilities for `level` (my term) are:
* debug
* error
* fatal
  * This causes Simutrans to soft crash (and displays the log entry to the player IIRC)
* message
* vmessage
  * "writes to log using va_lists" — for scripted scenarios??
* warning

Each of these is a separate function in `log.cc`.

#### who
`who` is intended for the name of the function making the log entry, which written in double quotation marks, e.g.
```c++
"karte_t::announce_server()"
```
(This is a convention; it appears that any [ASCII?] string could be inserted here)

#### format
`format` is the text string of the log entry in double quotation marks, e.g. 
```c++
"I am a log entry"
```

The text string in `format` can use the standard C++ syntax for inserting variables into strings, e.g. 
```c++
"The result of the calculation was %f", calculate_result()
```
where the `calculate_result()` function returns a `float` or `double`.
The function that handles the string formatting is [cstdio::vfprintf](https://cplusplus.com/reference/cstdio/vfprintf/); the [the list of variable codes is here](https://cplusplus.com/reference/cstdio/printf/).

#### A complete example
```c++
dbg->warning("karte_t::announce_server()", "Announcing to the server list took %f", announce_delay_in_seconds.count());
```

#### Beware multiple parameters

Calling the same function more than once seems to have unexpected results. Look at the following example

```c++
dbg->warning("example_t::use_example()", "Location 1 is %s and location 2 is %s", location1.get_fullstr(), location2.get_fullstr());
```

You are likely to get the same value for both parameters, even if your debugger shows `location2` is different from `location1`. I think this is because the order of evaluation of parameters isn't guaranteed in C++. The workaround is to create variables holding the values. For many strings in Simutrans, that's actually a pointer to the first character in the string. E.g. in the example above:

```c++
const char* location1_string = location1.get_fullstr();
const char* location2_string = location2.get_fullstr();
dbg->warning("example_t::use_example()", "Location 1 is %s and location 2 is %s", location1_string, location2_string);
```

## Enabling basic logging in a file

`#include "simdebug.h"`

TODO Is `dbg` is some kind of shortcut?

Most existing .cpp files will already #include this header.


## Debug log entries