### Scenario: an instant desync

If `debug 2` is set, an instant desync appears in `stdout` (or possibly `stderr`) as follows:

```cpp
Warning: karte_t::load():       loaded savegame from 4/1974, next month=-1585446912, ticks=-1589318218 (per month=1<<22)
Warning: nwc_ready_t::execute:  set sync_step=1 where map_counter=1941038
Warning: karte_t::network_game_set_pause:       steps=0 sync_steps=1 pause=0
Warning: karte_t:::do_network_world_command:    sync_step=2  server=[ss=2 st=0 nfc=2  rand=0 halt=501752296 line=8584 cnvy=2049
        ssr=8193,2210123293,0,2210123293,2210123293,501752296,501752296,501752296
        str=0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0
        exr=0,0,0,0,0,0,0,0
        sums=0,658549,2659294415,314213,380639,6,0,0,0,1787]
 client=[ss=2 st=0 nfc=2  rand=0 halt=501752296 line=8584 cnvy=2049
        ssr=8193,2210123293,0,2210123293,2210123293,501752296,501752296,501752296
        str=0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0
        exr=0,0,0,0,0,0,0,0
        sums=0,658416,2657463271,314213,380639,6,0,0,0,1787]

Warning: karte_t::network_disconnect(): Lost synchronisation with server. Random flags: 0
Warning: nwc_routesearch_t::reset:      all static variables are reset
Warning: karte_t:::do_network_world_command:    Disconnected due to checklist mismatch
```

We want to add more debugging information after the two checklists. That is, immediately before this "Lost synchronisation with server" message is sent.

### karte_t::network_disconnect()

That desync message is sent by the top-level function `karte_t::network_disconnect()` in [simworld.cc](https://github.com/jamespetts/simutrans-extended/blob/210bfad57f3dbb8ac3c6cbd88787efaf039dc5b4/simworld.cc#L11093). It has no parameters. We are interested in this part:

```c++
// force disconnect
	dbg->warning("karte_t::network_disconnect()", "Lost synchronisation with server. Random flags: %d", get_random_mode());
	network_core_shutdown();
```

So the disconnection is carried out by network_core_shutdown(). The message contains "Random flags", which is a signed integer returned by  get_random_mode().

This function is called by 5 functions:
* **karte_t::load**
* **karte::do_network_world_command**
* **network_world_command_t::execute**
* **nwc_ready_t::execute**
* **nwc_routesearch_t::execute**

#### Sidebar: get_random_mode() and random_origin

This a simple getter, in [utils/simrandom.cc](https://github.com/jamespetts/simutrans-extended/blob/210bfad57f3dbb8ac3c6cbd88787efaf039dc5b4/utils/simrandom.cc#L260), which returns `random_origin` as an unsigned 16-bit integer. So signedness changes for no apparent reason.

This is also declared in [utils/simrandom.cc](https://github.com/jamespetts/simutrans-extended/blob/210bfad57f3dbb8ac3c6cbd88787efaf039dc5b4/utils/simrandom.cc#L30), as follows:

```c++
static uint8 thread_local random_origin = 0;
```

Signedness is the same but now 8-bit. This is a static variable, so it is only available within this file and is not deallocated while the program runs. I assume we can ignore `thread_local` for now.

random_origin is initialized as 0 and is still 0 in our scenario, so we will assume it is uninteresting for our purpose.



### checklist_t::print()

The desync checklist is printed by the top-level function `checklist_t::print()` in [utils/checklist.cc](https://github.com/jamespetts/simutrans-extended/blob/master/utils/checklist.cc).

Its parameters are the `buffer` that it will print to (of type `cbuffer_t`) and the `entity` that it concerns, which I suspect is either `client` or `server`, but not certain.

