## Basic log entries

Entries take the format
```c++
dbg->level(const char *who, const char *format, ...);
```
Possibilities for `level` (my term) are:
* debug
* error
* message
* warning

`who` is normally the calling function written in double quotation marks, e.g.
```c++
"karte_t::announce_server()"
```

`format` is the text string of the log entry in double quotation marks, e.g. 
```c++
"I am a log entry"
```

The text string in `format` can use the standard C++ syntax for inserting variables into strings, e.g. 
```c++
"The result of the calculation was %f", calculate_result()
```
where calculate result returns a `float` or `double`.

A complete example:
```c++
dbg->warning("karte_t::announce_server()", "Announcing to the server list took %f", announce_delay_in_seconds.count());
```

## Debug log entries