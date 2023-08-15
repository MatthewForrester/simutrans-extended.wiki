## Scenario: an instant desync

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

## karte_t::network_disconnect()

That desync message is sent by the top-level function `karte_t::network_disconnect()` in [simworld.cc](https://github.com/jamespetts/simutrans-extended/blob/210bfad57f3dbb8ac3c6cbd88787efaf039dc5b4/simworld.cc#L11093). It has no parameters. We are interested in this part:

```c++
// force disconnect
	dbg->warning("karte_t::network_disconnect()", "Lost synchronisation with server. Random flags: %d", get_random_mode());
	network_core_shutdown();
```

So the disconnection is carried out by network_core_shutdown(). The message contains "Random flags", which is a signed integer returned by  get_random_mode() (see [appendix §1](#1-get_random_mode-and-random_origin)).

This function is called by 5 (Doxygen) to 8 (VSCode) functions:
* *karte_t::load* triggers a disconnect when a savegame is loaded, probably due to joins and the hourly reloads, so irrelevant
* *karte_t::process_network_commands* triggers a disconnect if there is a network activity problem, after printing a ""lost connection to server" debug message, which is not our scenario
* *nwc_ready_t::execute* has a use when "disconnecting due to map counter mismatch" which is not our scenario either
* *network_world_command_t::execute* triggers a disconnect when we might "want to execute something in the past?" 
* *karte_t::do_network_world_command* is the same in line 10648
* But in line 10673 it is triggered `if(client_checklist != server_checklist)`, which definitely looks like our call
* In line 10691 the disconnect is triggered due to ""skipping command due to checklist mismatch", which looks like a special case, similar to but perhaps not identical to our scenario
* *nwc_routesearch_t::execute* also triggers a disconnect when "this command should be executed in the past" , so irrelevant

## karte_t::do_network_world_command() L10673

```c++
void karte_t::do_network_world_command(network_world_command_t *nwc)
```

This is a top-level function in [simworld.cc](https://github.com/jamespetts/simutrans-extended/blob/210bfad57f3dbb8ac3c6cbd88787efaf039dc5b4/simworld.cc#L10642) and is one focus of our interest.

Its only parameter is a `*nwc`. This is a pointer to an object of type `network_world_command_t` ("commands that have to be executed at a certain sync_step", see [appendix §2](#§2_network_world_command_t)), i.e. a network world command. One of the network world commands is `nwc_check_t` which looks worthy of investigation too. 

It seems to consist of a series of checks that must be passed before "doing" (meaning uncertain) network world commands, beginning with:
* Do we "want to execute something in the past?" If so, disconnect (unless this check has been overridden by `ignore_old_events`).
* Are we trying to do something from another world/map? If so, print a debug warning.

If those checks are passed then we get to the random counter check:

```c++
	// check random counter?
```

Let's study this line by line.

```c++
	else if(  nwc->get_id()==NWC_CHECK  ) {
```

This calls the function get_id() so see whether it returns the enum entry NWC_CHECK for this instance of an nwc. If it does, we continue.

```c++
		nwc_check_t* nwcheck = (nwc_check_t*)nwc;
```

And so the pointer madness begins and I need to get some food or my brain will stop working altogether.

```c++
 		const uint32 server_sync_step = nwcheck->server_sync_step;
```


## checklist_t::print()

The desync checklist is printed by the top-level function `checklist_t::print()` in [utils/checklist.cc](https://github.com/jamespetts/simutrans-extended/blob/master/utils/checklist.cc).

Its parameters are the `buffer` that it will print to (of type `cbuffer_t`) and the `entity` that it concerns, which I suspect is either `client` or `server`, but not certain.

## Appendices

#### §1 get_random_mode() and random_origin

This a simple getter, in [utils/simrandom.cc](https://github.com/jamespetts/simutrans-extended/blob/210bfad57f3dbb8ac3c6cbd88787efaf039dc5b4/utils/simrandom.cc#L260), which returns `random_origin` as an unsigned 16-bit integer. So signedness changes for no apparent reason.

This is also declared in [utils/simrandom.cc](https://github.com/jamespetts/simutrans-extended/blob/210bfad57f3dbb8ac3c6cbd88787efaf039dc5b4/utils/simrandom.cc#L30), as follows:

```c++
static uint8 thread_local random_origin = 0;
```

Signedness is the same but now 8-bit. This is a static variable, so it is only available within this file and is not deallocated while the program runs. I assume we can ignore `thread_local` for now.

random_origin is initialized as 0 and is still 0 in our scenario, so we will assume it is uninteresting for our purpose.

#### §2 network_world_command_t

This class is defined in [network/network_cmd_ingame.h](https://github.com/jamespetts/simutrans-extended/blob/210bfad57f3dbb8ac3c6cbd88787efaf039dc5b4/network/network_cmd_ingame.h#L177) and inherits(?) from network_command_t. It has protected member variables sync_step and map_counter. It has an overloaded `operator<=` which is something to do with sync_step. Subclasses include nwc_sync_t, nwc_routesearch_t, and criticaly for our purpose **nwc_check_t**.