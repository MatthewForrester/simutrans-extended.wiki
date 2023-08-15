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

## karte_t::do_network_world_command() L10642

```c++
void karte_t::do_network_world_command(network_world_command_t *nwc)
```

This is a top-level function in [simworld.cc](https://github.com/jamespetts/simutrans-extended/blob/210bfad57f3dbb8ac3c6cbd88787efaf039dc5b4/simworld.cc#L10642) and is one focus of our interest.

Its only parameter is a `*nwc`. This is a pointer to an object of type `network_world_command_t` ("commands that have to be executed at a certain sync_step", see [appendix §2](#§2_network_world_command_t)), i.e. a network world command. One of the network world commands is `nwc_check_t` which looks worthy of investigation too. We're going to call this "the pointer to our NWC".

(I wonder whether the creation of this pointer might actually be the instantation of an object of the network_world_command_t class, if what is passed is an uninstantiated 'record'/struct with only static member variables. I guess it depends what is passed.)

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

This uses the arrow operator, which is a way to access a member function/variable through a pointer. So in this case, we call the function get_id() of the pointer to our NWC to so see whether it returns the enum entry NWC_CHECK for this instance of an nwc. If it does, we continue.

```c++
		nwc_check_t* nwcheck = (nwc_check_t*)nwc;
```

We now declare a local pointer variable `nwcheck` of type `nwc_check_t`. It points to the pointer that has been passed in the function parameter and casts it from network_world_command_t to nwc_check_t. So we have a pointer to the same memory address, but we are now able to handl it with the properties of the subclasss nwc_check_t rather than the more general network_world_command_t.

```c++
        const uint32 server_sync_step = nwcheck->server_sync_step;
```

We now declare a unsigned 32-bit local read-only variable `server_sync_step` and initialize it to the server_sync_step member variable of the pointer to our NWC.


```c++
        // this was the random number at the previous sync step on the server
		const checklist_t &server_checklist = nwcheck->server_checklist;
```

This uses the pass-by-reference operator `&`; it is written here as a prefix to the object name `&server_checklist` but confusingly [this has identical effects](https://www.learncpp.com/cpp-tutorial/lvalue-references/) to using as a suffix of the type `checklist_t&`. (For `checklist_t`, see [appendix 3](#§3_checklist_t)). So we create a local read-only reference of type `checklist_t` to the `server_checklist` member of the object pointed to by nwcheck, which is the pointer to our NWC. This local read-only reference is also called `server_checklist`.

```c+++
        const checklist_t client_checklist = LCHKLST(server_sync_step);
```

Now we create a local read-only variable of type `checklist_t`, called `client_checklist`. At first sight this looks like it is obtained from a call to a function LCHKLST() using parameter server_sync_step, but I am wary of that interpretation because LCHKLST is all-uppercase and VSCode colours it differently from function calls. 

#### Excursus into LCHKLST (move to appendix?)

`LCHKLST` is declared as a preprocessor `#define` [over in simworld.h](https://github.com/jamespetts/simutrans-extended/blob/210bfad57f3dbb8ac3c6cbd88787efaf039dc5b4/simworld.h#L527) as follows:

```c++
#define LCHKLST(x) (last_checklists[(x) % LAST_CHECKLISTS_COUNT])
```

The context is declaring private members of the class karte_t.

This macro means `(last_checklists[(x) % LAST_CHECKLISTS_COUNT])` where `x` is the macro parameter.

This refers back to another preprocessor macro #LAST_CHECKLISTS_COUNT which is #defined [a few lines before](https://github.com/jamespetts/simutrans-extended/blob/210bfad57f3dbb8ac3c6cbd88787efaf039dc5b4/simworld.h#L524) as literal integer 64.

In between those two #defines in simworld.h are these lines:

```c++
	/// @note variable used in interactive()
	checklist_t last_checklists[LAST_CHECKLISTS_COUNT];
```

When expanded this declares a karte_t private member array called `last_checklists`, containing 64 elements of type checklist_t (a struct). That is, 64 checklists.

And we remember that in this particular case, we know that `x` is `server_sync_step`. So we can now expand the `LCHKLST` macro as follows:

```c+++
(last_checklists[(server_sync_step) % 64])
```

So we are going to calculate server_sync_step modulo 64, which probably means that we are only storing the 64 most recent checklists (so "last" here means "most recent") and using this to grab the most recent one more cheaply than moving all the checklists along one place when a new one is added. 

Having spent a couple of hours figuring this out, we can now return to do_network_world_command_t().

#### Back to karte_t::do_network_world_command_t() at L10662

So we can expand the line we are interested in as follows:

```c+++
        const checklist_t client_checklist = (last_checklists[(server_sync_step) % 64]);
```

So this means: assign, to a read-only variable `client_checklist` of the struct type checklist_t, the value of the checklist for (the current?) server_sync_step.

need to finish excurses first.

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

This class is defined in [network/network_cmd_ingame.h](https://github.com/jamespetts/simutrans-extended/blob/210bfad57f3dbb8ac3c6cbd88787efaf039dc5b4/network/network_cmd_ingame.h#L177) and inherits(?) from network_command_t. It has protected member variables sync_step and map_counter. It has an overloaded `operator<=` which is something to do with sync_step. Subclasses include nwc_sync_t, nwc_routesearch_t, and critically for our purpose **nwc_check_t**.

#### §3 checklist_t

`server_checklist` has the type `checklist_t`. This type is defined in [utils/checklist.h](https://github.com/jamespetts/simutrans-extended/blob/210bfad57f3dbb8ac3c6cbd88787efaf039dc5b4/utils/checklist.h#L18) as a struct containing the numerous unsigned integers familiar from our scenario, such as `hash`, `convoy entry`, and the ??arrays `rand` and `debug_sum`.

This file also declares three(!) functions called checklist_t(), distinguished by their parameters, and overloads the operator `==` and `!=`. I think it is safe to assume that these check the identity of two objects of this type.