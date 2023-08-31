## Scenario: an instant desync

When a network game desyncs, a window pops up containing the message "Lost synchronisation with server." with a new line after "synchronisation".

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

TODO: And perhaps in the pop-up window too.
TODO: Why does the `karte_t::network_disconnect()` log entry (which is just before the info window is created) appear before the `karte_t:::do network_world_command` log entry? And why does the latter apparently contain a typo?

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

#### Context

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

#### Setting up the random counter checklists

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

```c++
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

```c++
(last_checklists[(server_sync_step) % 64])
```

So we are going to calculate server_sync_step modulo 64, which probably means that we are only storing the 64 most recent checklists (so "last" here means "most recent") and using this to grab the most recent one more cheaply than moving all the checklists along one place when a new one is added. 

Having spent a couple of hours figuring this out, we can now return to do_network_world_command_t().

#### Back to karte_t::do_network_world_command_t() at L10662

So we can expand the line we are interested in as follows:

```c++
        const checklist_t client_checklist = (last_checklists[(server_sync_step) % 64]);
```

So this means: assign, to a read-only variable `client_checklist` of the struct type checklist_t, the value of the checklist for (the current?) server_sync_step.

#### Printing to the buffer

We have now reached a new "paragraph" of code.

```c++
        cbuffer_t buf;
		server_checklist.print(buf, "server");
		buf.append(" ");
		client_checklist.print(buf, "client");

		dbg->warning("karte_t:::do_network_world_command", "sync_step=%u  %s", server_sync_step, buf.get_str());
```

The first line creates a local variable `buf` of type `cbuffer_t`. This type is defined in `utils/cbuffer_t.h` as "A character buffer. Main operation is 'append'".

The second line calls the `print()` member function on `server_checklist`. This is defined over in checklist.h::checklist_t and is discussed in more detail below. It will print the server checklist to `buf`.

The third line appends a single space to `buf` using the `append` member function which "Appends text, at most n characters worth. Buffer will be extended if needed." If we look back at our scenario text, I speculate that this is the reason why the client checklist appears on a new line but the server checklist does not.

TODO: Try duplicating the third line in front of the first line to see whether it makes the server and client checklists line up more nicely. Although beware that appending to `buf` when it's empty might cause weirdness/UB.

The fourth line prints the client checklist (chosen by `server_sync_step` to `buf`.

The final line sends a debug warning reporting the value of `server_sync_step` and then uses the `get_str()` member function to finally print out the contents of the `buf` buffer. This produces most of the output seen in our scenario.

But we have not finished. We are still the "random counter?" check of do_network_world_command().

#### Checklist mismatch check

The next paragraph is an actual synchronization check (there may be others, of course).

```c++
		if(client_checklist != server_checklist)
```

We use the `checklist_t` overloaded `operator!=` to compare the two checklists. If they do not match....

```c++
		{
			network_disconnect();
```

...we summon the core  disconnection function.

The next two lines are labelled

```c++
			// output warning / throw fatal error depending on heavy mode setting
```

and require further careful study.

```c++
			void (log_t::*outfn)(const char*, const char*, ...) = (env_t::network_heavy_mode == 2 ? &log_t::fatal : &log_t::warning);
```

This begins with `void`, like a function declaration. But it isn't a conventional one, because there are no curly brackets to define the function and its return. And VSCode can't find `*outfn` used anywhere except these two lines. After half an hour's googling (Stack Overflow [to the rescue](https://stackoverflow.com/questions/840501/how-do-function-pointers-in-c-work) once again!), I have discovered that this a function pointer. So this line creates a function pointer called `*outfn` in class log_t (??) with no return type that apparently takes an indeterminate number of read-only pointers to characters as parameters. This can operate in two ways:
* The command-line parameter `env_t::network_heavy_mode` may be set to 2. According to t[he forum post on heavy mode](https://forum.simutrans.com/index.php/topic,21211.msg198073.html#msg198073), this "Stores the adler32 hash of the game state for every sync_step and compares the hashes every server_frames_between_checks sync_steps. Essentially this replaces the current checklist mechanism by a game state hash comparison. ... additionally, both client and server save the game for every sync_step to <user_dir>/save/heavy/ and abort on connection loss/desync to allow comparing the save at the exact sync_step where the desync occurred. As this generates a lot of disk IO, using a ramdisk is recommended." In this case, the function pointer points to the address of `log_t::fatal`, a member function of log_t, which "writes an error into the log/stderr and aborts the program".
* If the command-line parameter is not 2, then the function points to the address of `log_t::warning`, a member function of log_t, which "writes a warniong into the log/stderr".

In both cases, the first parameter is internally `who` and the second is `format`, which in this case probably means something like 'a string formatted for printf-style printing including variables' and the indeterminate subsequent parameters would be variables that would be incorporated into the string through format specifiers.


```c++
			(dbg->*outfn)("karte_t:::do_network_world_command", "Disconnected due to checklist mismatch" );
		}
```

This calls the appropriate member function of the logger instance `dbg`. The first parameter (`who`) is the name of this function and the second parameter (`format`) is the error message that we ends our scenario. This is the only place in the code where this phrase appears, so we can be certain that this error message is being printed from this function.

TODO: Which begs the question, how did `Warning: nwc_routesearch_t::reset:      all static variables are reset` get there, in between the messages printed by lines 10669 and 10676? That's weird. Maybe because the PE runs in a separate thread to whatever is calling do_network_world_command()??

## checklist_t::print()

The desync checklist is printed by the top-level function `checklist_t::print()` in [utils/checklist.cc](https://github.com/jamespetts/simutrans-extended/blob/master/utils/checklist.cc).

Its parameters are the `buffer` that it will print to (of type `cbuffer_t`) and the `entity` that it concerns, which I suspect is either `client` or `server`, but not certain.

## "Lost synchronisation with server."

This message is sent by `karte_t::network_disconnect()`, found [in simworld.cc](https://github.com/jamespetts/simutrans-extended/blob/210bfad57f3dbb8ac3c6cbd88787efaf039dc5b4/simworld.cc#L11103).

It is created using the function `create_win()`, but for added fun, VSCode reports two functions with this name: one with 3 parameters and one with 6 parameters, both in `gui/simwin.cc`. This call has five parameters, because of course it does:

```c++
create_win( display_get_width()/2-128, 40, new news_img("Lost synchronisation\nwith server."), w_info, magic_none);
```

If we compare these to [the later and longer of the two functions in gui/simwin.cc](https://github.com/jamespetts/simutrans-extended/blob/210bfad57f3dbb8ac3c6cbd88787efaf039dc5b4/gui/simwin.cc#L771)...

```c++
int create_win(scr_coord_val x, scr_coord_val y, gui_frame_t* const gui, wintype const wt, ptrdiff_t const magic, bool move_to_full_view)
```

...then we get a match for the window's width, height, content, 'wintype' and 'magic number status', but the final boolean is missing. Apparently, it is possible to omit the later parameters in function calls if you are content to use the values with which they were initialized (see the "second way" [in this Stack Overflow answer](https://stackoverflow.com/a/32191980/9721173)). 

Two things are noteworthy here. Firstly, the newline after synchronisation is (as I suspected) intentional. Secondly, the call does not set the window width, though it might be an attribute of the 'wintype' or another parameter. But I am pretty certain that I have read that the maximum window width is a pakset or game setting and that this is intentionally small to allow for Standard's use on Android and similar platforms with very narrow screens, which might be something Extended can abandon.


## Debug sums

The numbers I am getting reported for debug sums do not make sense to me. They seem to be one index too high, both in hand observations and with my in-game convoy identifier. In addition, I notice that debug_sum[0] is always 0, which surprises me. So let's investigate the debug sums.

They are declared in utils/checklist.h within `checklist_t`'s private struct `checklist_t`:

```c++
	uint32 debug_sum[CHK_DEBUG_SUMS];
```

where 

```c++
#define CHK_DEBUG_SUMS 10
```

i.e. there are ten entries in the array so 10 is one higher than the highest index value, 9.

They can be set by `checklist_t`'s public member function `checklist_t`, through the parameter *_debug_sums.

#### add_to_debug_sums()

But they are normally set by a function declared [in simworld.h's](https://github.com/jamespetts/simutrans-extended/blob/210bfad57f3dbb8ac3c6cbd88787efaf039dc5b4/simworld.h#L957) `karte_t` public member function `add_to_debug_sums`, which is `inline void` (remember that `inline` is no guarantee that the compiler will actually inline it). It takes two parameters, the `debug_sums` index as a `uint8` and the value to be added to the debug sum (we'call it the 'additional value') as a `uint32`. It adds the additional value to the present value. It is worth restating here that this function is `void`; there is **no** return value. It all seems straightforward.

#### sync_step()

Debug sums 0 to 4 are set [in simconvoi.cc's](https://github.com/jamespetts/simutrans-extended/blob/210bfad57f3dbb8ac3c6cbd88787efaf039dc5b4/simconvoi.cc#L1368) `sync_step()` function, one of the most important in Simutrans. A comment explains:

```c++
    // Debug sums:
	// The difference of sums[1] should be divisible by the difference of sums[0] whenever a single convoi is out of sync.
	// They should be kept low enough to avoid excessive overflow that would make this impractical
```

Let's take this line by line again.

```c++
	uint32 sum = (v.get_mantissa() % 256) + 1;
```

We have a unsigned integer local variable called `sum`. Its value is affected by the `get_mantissa()` member function of `v`. 

#### Excursus: get_mantissa()

`get_mantissa` is defined [in float23e8_t.h's](https://github.com/jamespetts/simutrans-extended/blob/210bfad57f3dbb8ac3c6cbd88787efaf039dc5b4/float23e8_t.h#L310) `float32e8_t` class as an 'inline' public member function of type `uint32` "[f]For efficient use in checksums". It returns `m`, which is defined [earlier]((https://github.com/jamespetts/simutrans-extended/blob/210bfad57f3dbb8ac3c6cbd88787efaf039dc5b4/float23e8_t.h#L53) in the class as a protected member variable of type `uint32` accompanied by a `sint16` sister `e` for the exponent and a `bool called `ms` which is ??initialized (using `ms:1`) as the sign of the mantissa (perhaps this is the [hidden bit](https://en.wikipedia.org/wiki/Mantissa_(floating_point_number)#Significands_and_the_hidden_bit) of binary mantissas?). There are accommpanied by what perhaps might be an 'initializing' (is that a thing?) protected member function:

```c++
	inline void set_zero() { m = 0L; e = 0; ms = false; }
```

There are also more than overloaded operators than the loading bay of a Tesco distribution depot, which may or may not be relevant.

There must be somewhere that sets the mantissa but as this is a long header file with many variations depending on type (polymorphism??), let's see if we can trace the one we want more directly.

#### Back to sync_step()

`v` is defined [in simconvoi.h's](https://github.com/jamespetts/simutrans-extended/blob/210bfad57f3dbb8ac3c6cbd88787efaf039dc5b4/simconvoi.h#L457) `convoi_t` class as a `float32e8_t` private member variable. It's set by `convoi_t::set_akt_speed()`, which is called from half a dozen places (not including `sync_step()` but I believe that `step()` is more frequent anyway). It uses `speed_to_v` which is called-indirectly-by-3-hops by `sync_step()`, in `calc_move()`. Which is important, because that's the only other function that uses `v`.

#### Excursus into calc_move()

It it declared and defined [in simconvoi.h's](https://github.com/jamespetts/simutrans-extended/blob/210bfad57f3dbb8ac3c6cbd88787efaf039dc5b4/simconvoi.h#L261) `convoi_t` class as an 'inline' public member variable with no return value:

```c++
	inline void calc_move(const settings_t &settings, long delta_t, sint32 akt_speed_soll, sint32 next_speed_limit, sint32 steps_til_limit, sint32 steps_til_brake, sint32 &akt_speed, sint32 &sp_soll, float32e8_t &akt_v)
	{
		validate_weight_summary();
		convoy_t::calc_move(settings, delta_t, weight, akt_speed_soll, next_speed_limit, steps_til_limit, steps_til_brake, akt_speed, sp_soll, akt_v);
	}
```

There is a comment underneath the function saying "// BG, 31.12.2012: end of virtual methods of lazy_convoy_t." Bernd Gabriel committed the current version of calc_move() with comment "convoi_t becomes a lazy_convoy_t", so it's presumably relevant. Note that convoy (the vehicle physics classes) ≠ convoi (the on-map movement classes, roughly speaking).

#### Back to the interesting bit of sync_step()


```c++
	welt->add_to_debug_sums(0, sum);
	welt->add_to_debug_sums(1, sum * self.get_id())
```

For discussion of `self`, see [here](https://github.com/MatthewForrester/simutrans-extended/wiki/Convoi-handles-and-iterators#convoihandle_t).
For discussion, of `.get_id()`, see [here](https://github.com/MatthewForrester/simutrans-extended/wiki/Convoi-handles-and-iterators#back-to-quickstone_tpl).

**COULD THE LOGGING BUG BE CAUSED BY AN INCORRECT NUMBER OF %uS IN CHECKLIST_T::PRINT??**
Yes, it was!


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