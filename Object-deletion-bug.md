(Read the main sections from bottom to top and subsections within them from top to bottom)

[Existing bug report](https://forum.simutrans.com/index.php/topic,23771.msg212271.html#msg212271)

NEW: [Possibly relevant thread about a race condition in obj_t::remove()](https://forum.simutrans.com/index.php/topic,20994.msg196008.html#msg196008)

# Draft reply

Thank you so much for taking the time to respond, Prissi.

> Assuming that the moving logic is still the same as standard, private cars are moved by a list at each sync_step and removed if they return not true for the sync_step(). This was done to avoid exactly what you describe, i.e. the removing from the sync_list and from the tile is synchronised.

The 'skeleton' of the sync-step code is the same as Standard (karte_t::sync_list_t::sync_step only differs by a single class name), but as you'd expect there are many extra elements. I only noticed one that looks relevant, in private_car_t::sync_step(), where Extended gives private cars 3x longer time_to_life if they are still far away from their destination. So I think private cars that can't move will be deleted more slowly.

> The leave_tile() still allows to enter the next tile was to remedy errors with an overfull obj_list. But then the car (if enter fails) should probably set the obj_not on map error. 

TODO: Check in the debugger whether objects that trigger the leave_tile() message subsequently gain the not_on_map flag, if it's possible to check member variable changes in that way.

GDB can't print the values of get_flag(not_on_map) or for that matter get_typ(). I'd need to write a special function that casts them to a C-style string. Poo.

> . However, since at max 200 pedestrians are allowed on a tile, and less than four cars will fit (as cars must spawn or placed on empty tiles), I fail to see how one can reach this condition. 

You wrote this code, so you would know. But I thought that in Extended it must be possible to have more than four cars on a tile, because many times I have manually deleted dozens of cars from a tile. 

> Are you sure it is a car and not a pedestrian? Those are added last and can pile up on stop tiles near busy stops. Standard discards pedestrians whenever they do not fit, but I would not rule out some errors there as this limit is rarely reached.

It's always possible that I've made a mistake, but that is what the output says. In the case of the obj_t::~obj_t() warning, the backtraces always leads to private_car_t::~private_car_t(), so they must be private car objects. In the case of the vehicle_base_t::leave_tile() error, the error message always reports that the objects are type 65, i.e. private cars.

TODO: Use object->get_typ() on the objects from both logged messages to see what type they are. Pedestrians are ?64 and citycars are 65.

TODOMAYBE: Print the objlist on the critical tile and see what's actually there. Have to iterate through using obj_t* an_object objlist.bei(uint8 index-of-objlist) until it returns NULL.

# Draft post

I have done more investigation into this issue and I have bad news. CarFactory1950 https://github.com/jamespetts/simutrans-pak128.britain/blob/e36ec2321681baa06654be06e4b169965c0beec9/industry/car-factory.dat#L361 is essentially unplayable and it actually causes errors in the Extended program.

### Signs: unplayability

I did manage to succeed where B-B failed and get the Car Factory working:

https://imgbox.com/4hXwnY59
https://imgbox.com/OExQeSaO
https://imgbox.com/SXjch0vl
[URL=https://imgbox.com/4hXwnY59][IMG]https://thumbs2.imgbox.com/b5/4d/4hXwnY59_t.png[/IMG][/URL] [URL=https://imgbox.com/OExQeSaO][IMG]https://thumbs2.imgbox.com/4c/41/OExQeSaO_t.png[/IMG][/URL] [URL=https://imgbox.com/SXjch0vl][IMG]https://thumbs2.imgbox.com/9b/39/SXjch0vl_t.png[/IMG][/URL]

For a decade the Jobs Available total stayed in the 47,975-48,000 range. I eventually managed to get the factory started once about 9,000 commuters were registering, and as you can see it is currently running with about 13,000 commuters, which makes the factory barely operational (5% = about a dozen cars a month). 

However, this required an enormous effort. Firstly, I am running trains and buses from all these towns into the station near the Car Factory, with a tramway for the final stretch:

These are very large cities by Simutrans standards (the largest city in B-B5 was about 150,000 in this era), and they are supplemented by commuters by plane from other areas of the map too. I was fortunate that by chance there were 400,000 people living fairly close to the Car Factory. But inevitably the more places you connect, the more irrelevant traffic you get on the convoys intended for Car Factory commuters. I cannot be certain exactly what factor finally got the Car Factory started, but I think it was one of two things.

Firstly, I manually built a load of level 36 tower blocks near the Car Factory and also built a 'New Town' of level 24/36 tower blocks around a railway station just along the mainline from the Car Factory:



These large buildings approximately never§ appear automatically in Extended (another bug!), but they mostly house exactly the Low class people that the Car Factory wants, which is very helpful in the 1950s when normal city growth overwhelmingly creates Medium commuters. 

Note that this strategy isn't available to Bridgewater-Brunel players, who can't place these buildings and can only create new towns with the wrong class of commuter. And they are unlikely to be as lucky as I was, with the factory appearing near a cluster of big cities.

Secondly, the car ownership levels also naturally rise during the 1950s and this might have also played a role as more commuters could drive to the Car Factory. However, there is also contradictory evidence. For unrelated reasons (I was fed up of private car unstable equilibria ruining my bus routes TT), I halved the car ownership levels in privatecar.tab.... and the number of commuters arriving at the Car Factory actually *increased*. So I think private cars might have been hindering more than they were helping, and they were certainly hindering me from having fun. The road next to the Car Factory was insanely congested and I cannot clear the road tile that gives access to it. I used bypasses, dual carriages, roundabouts, traffic lights, one-way systems, and manual deletion to try and handle the private cars and buses going to and from the town with the Car Factory, but they keep coming. And as private cars tend to do, they're polluting their environment, specifically the log file....

### Symptoms: private cars errors

#### Log messages

As I have played on this map, the following warning and error have appeared more and more in the debug log:

```c++
Warning: obj_t::~obj_t():	couldn't remove 0x7abf7c2d0150 from 2106,1967,15
ERROR: vehicle_base_t::leave_tile():	'typ 65' 0x7abf98199030 could not be removed from 2106 1967
For help with this error or to file a bug report please see the Simutrans forum:
https://forum.simutrans.com
```

(2106,1967,15) is the access tile for the Car Factory and "typ 65" is "roaduser" vehicles, a.k.a. private cars or citycars. Last week these messages were appearing about 4 times per real-life minute. I am not saying my road layout is perfectly optimal, far from it, but it seems plausible that these messages are a result of excessive traffic from the Car Factory swamping that tile.

Each message occurs for a different vehicle every time, i.e. neither is ever run on the same vehicle more than once (assuming the pointers are stable). Based on a small sample, I think the warning and the error occur for completely different sets of vehicles, again assuming the pointers don't change.

I have tried to find the root cause of each message.

#### "obj_t::~obj_t()

This warning comes from /obj/simobj.cc:93 https://github.com/jamespetts/simutrans-extended/blob/4dab37b168f7d519f988d283b741ad62845aa68b/obj/simobj.cc#L93. The ~obj.t() destructor looks up the vehicle's tile and tries to remove it from the tile's objlist through a call chain that ultimately reaches objlist_t::remove(), which we'll explore later. If this fails, the destructor tries to find another tile (boden) at a different Z-height of the same XY co-ordinates. If that succeeded, then it would log a warning that I never see.

If the destructor hasn't found this object, it then searches the objlist of every tile on the entire map for it, which must be hurting performance. Again, if the vehicle was removed, then it should show a warning message, which I never see. So these vehicles are never getting removed from the objlist by this process.

The function never reaches a return statement since it can't find the object in an objlist. However, since this is a destructor, the function still returns and AFAIK the object is still deleted.

I set watchpoints for both messages in a debugger. Here's the interesting parts of a typical backtrace for this one:

```c++
Thread 1 "simutrans-exten" hit Breakpoint 2, obj_t::~obj_t (this=0x7fff340a04a0, __in_chrg=<optimised out>) at obj/simobj.cc:93
93                      dbg->warning("obj_t::~obj_t()","couldn't remove %p from %d,%d,%d",this, pos.x , pos.y, pos.z);
(gdb) bt
#0  obj_t::~obj_t (this=0x7fff340a04a0, __in_chrg=<optimised out>) at obj/simobj.cc:93
#1  0x0000555555c91a56 in vehicle_base_t::~vehicle_base_t (this=0x7fff340a04a0, __in_chrg=<optimised out>) at vehicle/../vehicle/vehicle.h:62
#2  0x0000555555caf165 in road_user_t::~road_user_t (this=0x7fff340a04a0, __in_chrg=<optimised out>) at vehicle/simroadtraffic.cc:66
#3  0x0000555555cb07a7 in private_car_t::~private_car_t (this=0x7fff340a04a0, __in_chrg=<optimised out>) at vehicle/simroadtraffic.cc:431
#4  0x0000555555cb07f8 in private_car_t::~private_car_t (this=0x7fff340a04a0, __in_chrg=<optimised out>) at vehicle/simroadtraffic.cc:431
#5  0x0000555555c5a220 in karte_t::sync_list_t::sync_step (this=0x55557d0332c0, delta_t=100) at simworld.cc:4251
```

(BTW the line number for frame #2 seems to be wrong, perhaps due to preprocessor or overloading shenanigans.)

Frame #5 has the first real game logic in the call chain; the object is deleted by the third line of this snippet:
```c++
 			case SYNC_DELETE:
				currently_deleting = ss;
				delete ss;
				currently_deleting = NULL;
				/* fall-through */
```

I'm completely unfamiliar with the private car state machine, but it seems that it's trying to delete the cars and necessarily succeeds despite the unsuccessful search of objlists. 

#### vehicle_base_t::leave_tile()

This error message is at /vehicle/vehicle.cc:L242 https://github.com/jamespetts/simutrans-extended/blob/4dab37b168f7d519f988d283b741ad62845aa68b/vehicle/vehicle.cc#L242		

We take this path if the vehicle does NOT have the not_on_map flag AND (it doesn't have a grund OR obj_remove(this) returned false). That last function ultimately reaches objlist_t::remove(), which we mentioned earlier. And although the code is different, the next steps are effectively the same. We look for another tile (boden) at a different Z-height of the same XY co-ordinates. If that succeeded, then it would give a warning message ("should have been...") that I never see. If it fails, then we likewise search the objlist of every tile on the entire map for it, and again the absence of a success message in the log proves that the search always fails.

So if we put the two messages I do see in the log together, the game is searching the objlists on all 25 million tiles on my map roughly four times a minute. Ouch!

Watching for this error in the debugger, this is the interesting part of a typical backtrace:
```c++
#0  vehicle_base_t::leave_tile (this=0x7fff34010900) at vehicle/vehicle.cc:242
#1  0x0000555555cb49f6 in private_car_t::hop (this=0x7fff34010900, to=0x5555a1e9e3a8) at vehicle/simroadtraffic.cc:1343
#2  0x0000555555cb9b3a in vehicle_base_t::do_drive (this=0x7fff34010900, distance=7104) at vehicle/vehicle.cc:334
#3  0x0000555555cb10a1 in private_car_t::sync_step (this=0x7fff34010900, delta_t=63) at vehicle/simroadtraffic.cc:543
#4  0x0000555555c5a1e7 in karte_t::sync_list_t::sync_step (this=0x55557d0332c0, delta_t=63) at simworld.cc:4246
#5  0x0000555555c5a454 in karte_t::sync_step (this=0x55557d02dbc0, delta_t=63, do_sync_step=true, display=true) at simworld.cc:4319
#6  0x0000555555be5087 in interrupt_check (caller_info=0x555555d635c0 "simworld.cc:5497") at simintr.cc:113
#7  0x0000555555c5ecce in karte_t::step (this=0x55557d02dbc0) at simworld.cc:5497
#8  0x0000555555c752ab in karte_t::interactive (this=0x55557d02dbc0, quit_month=2147483647) at simworld.cc:11232
```

A quick glance suggests that private_car_t::hop() is called when a private car moves to another tile. The function doesn't actually check whether leave_tile() succeeds, so AFAIK this bug isn't actually stopping the cars moving to another tile.

### Partial diagnosis: private car errors

### objlist_t::remove()

Calling objlist_t::remove() on backtraced objects in the debugger returned FALSE.

Both log messages indicate this function is failing to complete. The definition is at /dataobj/objlist.cc:L509 https://github.com/jamespetts/simutrans-extended/blob/4dab37b168f7d519f988d283b741ad62845aa68b/dataobj/objlist.cc#L509 . Thankfully someone wrote a quick return path for tiles with empty or minimal objlists, but normally the function searches the objlist for an object and if it's found, moves everything above it in the objlist down one place, effectively deleting it. The fact the function is returning false shows that these private cars are not in the objlist for the tile outside the car factory, even though the game expects them to be there (presumably based on the co-ordinate member variables of the private car objects).

This function makes use of two member variables of the objlist. capacity is an uint8, the "Number of items which can be stored without expanding // zero indicates empty list!" according to the code comments. top is another uint8,which is "0-based index of the next free entry after the last element therefore also the count of number of items which are stored". 

So it seems likely that objlists are limited to 255 objects. That is made more plausible by these lines https://github.com/jamespetts/simutrans-extended/blob/4dab37b168f7d519f988d283b741ad62845aa68b/dataobj/objlist.cc#L265 in objlist_t::grow_capacity():

else if(capacity>=254) {
		// capacity exceeded ... (and no need for THAT many objects here ... )
		return false;
	}

The objlist_t is deep in the bowels of Simutrans and I have very little understanding of it. But at first sight it seems that it assumes you'd never have more than 255 objects on a tile. Well, the access tile for the Car Factory has a tram stop, which I think means at least 4 infrastructure objects, plus the occasional tram, plus many pedestrians. And that tile also has an unknown proportion of 13,000 commuters from the Car Factory generating private cars there too..... I can see how that might exceed the code's assumption that you'd never need more than 255 objects on a tile. And the Car Factory has the potential for 3½ times as many commuters!

But what I haven't been able to work out is why these private cars aren't present in the objlists. I don't think it's when private cars enter the road tile from another one, because vehicle_base_t::enter_tile() has an error message https://github.com/jamespetts/simutrans-extended/blob/4dab37b168f7d519f988d283b741ad62845aa68b/vehicle/vehicle.cc#L287 that would be logged. I'd plausibly expect that there's some part of the passenger generation code creating private car objects, but I've tried following a few plausible call chains (from both that end and the objlist_t::add() end) without getting anywhere so far, perhaps because my IDE is nearly as confused as I am by all the overloading and inheritance in the vehicle classes.

And TBH I can't really see the point in spending any more time investigating the exact mechanism by which this bug occurs. We know that it only occurs on this single tile on the map, which is the road tile for this colossal Factory. Shrinking the factory seems very likely to fix it.

### No reproducible case

Nonetheless, at the weekend, I spent an hour trying to create a reproducible case on a small and unmodded map, but I failed, because of the same staffing shortage problems that initially prompted this thread. I'll spare you the gory details unless you ask, but basically it would take several hours to build a save and network big enough to get the Car Factory chain working.

### Differential diagnosis

That does raise the theoretical possibility that the errors and warnings in the game are due to my modifications to the game and pakset. But I think that's very unlikely. My own code modifications were to the UI, the timing of autosaves, and city growth; I haven't touched factories, vehicles or passenger generation. I did use martin509's industry generation branch, but he's confirmed that it doesn't touch passenger generation. My other changes to the pakset were to namelists, regions, and unrelated factories (making sheep farms bigger to feed the Car Factory!), none of which should affect internals like the object destructor. Decreasing private car ownership rates in privatecar.tab is relevant, but should have helped the problem.

### Remedy?

It seems more sensible to focus on the hypothesis that CarFactory1950 is just too big and see whether making it smaller helps.

I do this with reluctance, because I can see why you'd want to have a very large car factory in pak128.Britain-Ex. Car factories were widely seen as the pinnacle of industrial power in 20th century Britain. The current value is a good faith attempt to represent that. But even in real life they weren't this big! The biggest I know of were Austin's gargantuan Longsight plant, which had about 25,000 workers at its peak, and Ford Dagenham, with up to 40,000. But bear in mind that Ford Dagenham was in a city of 8 million, the biggest in the world! B-B5's population peaked at about 4½ million, so expecting 1% of the population to work at a single plant is way out of scale. And while we all know the pakset balance is very much a work in progress, my Car Factory has 195 workers per car per month, which also seems excessive.

And ultimately, a factory that can't be operated online and causes bugs when it's operated in single-player just isn't fun.

So rather than spending more time trying to track down the cause of the bug, I propose to try to do some testing to try to find out if drastically shrinking the number of commuters required to operate the factory at full capacity stops the bug(s) occurring, with a view to making a Pull Request. The Extended .dat reference would also needs updating to warn against excessively high Factory commuters.

§ I scanned the four largest and four most densely populated cities at the end of B-B5, and found exactly one Level 24 residential building, and no Level 36s.

### Appendix: reproducible case

By manually building lots of Level 36 towers, both in the Car Factory's town and in new towns nearby, I got it to produce 12 cars. But then it stopped, probably because the nearby Car Dealership was stocked, and I couldn't restart it. I couldn't get any consumers or commuters to the Car Dealership in order to operate it. With hindsight, I should have expected this: the Car Dealership needs 72 commuters and the Car Factory needs 48,000, so (other things being equal) 99.85% of commuters are going be generated for the Car Factory. But the massive population increases were also causing attractions and other industries to mushroom everywhere (every flat tile on the map is occupied!), so it's also possible that the Car Factory itself short-staffed. I don't think I could create a reproducible case without spending hours on a large map building another megacity metro to serve the Car Factory, as well as a Car Dealership well beyond the comfortable journey time to the Car Factory. Again, I am reluctant to do that.

# Backtraces

### Breakpoints

In `hp-sauce-2603-dev` branch (remember to use debug executable):

1. For division by zero: `/utils/float32e8_t.cc:506`
2. For `obj_t::~obj_t(): couldn't remove...`: /obj/simobj.cc:93
3. For `ERROR: vehicle_base_t::leave_tile()...`: `/vehicle/vehicle.cc:242`

The tile of interest is (2106,1967).

### Backtrace 3(a)

```c++
#0  vehicle_base_t::leave_tile (this=0x7fff34010900) at vehicle/vehicle.cc:242
#1  0x0000555555cb49f6 in private_car_t::hop (this=0x7fff34010900, to=0x5555a1e9e3a8) at vehicle/simroadtraffic.cc:1343
#2  0x0000555555cb9b3a in vehicle_base_t::do_drive (this=0x7fff34010900, distance=7104) at vehicle/vehicle.cc:334
#3  0x0000555555cb10a1 in private_car_t::sync_step (this=0x7fff34010900, delta_t=63) at vehicle/simroadtraffic.cc:543
#4  0x0000555555c5a1e7 in karte_t::sync_list_t::sync_step (this=0x55557d0332c0, delta_t=63) at simworld.cc:4246
#5  0x0000555555c5a454 in karte_t::sync_step (this=0x55557d02dbc0, delta_t=63, do_sync_step=true, display=true) at simworld.cc:4319
#6  0x0000555555be5087 in interrupt_check (caller_info=0x555555d635c0 "simworld.cc:5497") at simintr.cc:113
#7  0x0000555555c5ecce in karte_t::step (this=0x55557d02dbc0) at simworld.cc:5497
#8  0x0000555555c752ab in karte_t::interactive (this=0x55557d02dbc0, quit_month=2147483647) at simworld.cc:11232
#9  0x0000555555bf31f2 in simu_main (argc=4, argv=0x7fffffffd978) at simmain.cc:1597
#10 0x0000555555c82938 in sysmain (argc=4, argv=0x7fffffffd978) at sys/simsys.cc:1094
#11 0x0000555555d11765 in main (argc=4, argv=0x7fffffffd978) at sys/simsys_s2.cc:1113

pl = 0x55555570980a <weg_t::wear_way(unsigned int)+132>
k = {x = 2106, y = 1967}
ok = 255
```

Let's find out why `gr->obj_remove(this)` failed by running it with `(gdb) call`. The key part is in `objlist_t::remove()`, so set breakpoint 4 there at `objlist.cc:509`.

We skip the `capacity == 0` and `1` cases. `capacity` is 254 and `top` is 253, ominously close to 255. I am not going to iterate up to 253 times to find this vehicle. But `remove()` returned false, so didn't find anything.

Stepping through, the log prints `ERROR: vehicle_base_t::leave_tile():    'typ 65' 0x7fff34010900 could not be removed from 2106 1967`.

Type 65 is "road user" as per `obj/simobj.h:154`. That rules out the trams, which is helpful. But "road user" is different from "road vehicle". I wonder if it means private cars or something else? And in fact it does seem to be private cars as per `boden/grund.h:71:

```c++
template<> struct map_obj<private_car_t>  { static const obj_t::typ code = obj_t::road_user;    };
```

The `planquadrat*` for the tile of death is 0x7ffeafd947e8.

Ah, interesting. Vehicle.cc:262 `pl->get_boden_von_obj(this);` returns 0x0, i.e. NULL! Drilling down through the calls, this ultimately relies on a loop through the `some` array of the `objlist`, which is the same mechanism as `objlist_t::remove()`, so it's not surprising that it still can't find the privatecar.

I guess the basic problem here is that there's no check to see if `leave_tile()` is successful.

### Backtrace 3(b)

```c++
Thread 1 "simutrans-exten" hit Breakpoint 3, vehicle_base_t::leave_tile (this=0x7fff38081990) at vehicle/vehicle.cc:242
242                     dbg->error("vehicle_base_t::leave_tile()","'typ %i' %p could not be removed from %d %d", get_typ(), this, get_pos().x, get_pos().y);
(gdb) bt
#0  vehicle_base_t::leave_tile (this=0x7fff38081990) at vehicle/vehicle.cc:242
#1  0x0000555555cb49f6 in private_car_t::hop (this=0x7fff38081990, to=0x5555a1e9e3a8) at vehicle/simroadtraffic.cc:1343
#2  0x0000555555cb9b3a in vehicle_base_t::do_drive (this=0x7fff38081990, distance=62598) at vehicle/vehicle.cc:334
#3  0x0000555555cb10a1 in private_car_t::sync_step (this=0x7fff38081990, delta_t=68) at vehicle/simroadtraffic.cc:543
#4  0x0000555555c5a1e7 in karte_t::sync_list_t::sync_step (this=0x55557d0332c0, delta_t=68) at simworld.cc:4246
#5  0x0000555555c5a454 in karte_t::sync_step (this=0x55557d02dbc0, delta_t=68, do_sync_step=true, display=true) at simworld.cc:4319
#6  0x0000555555be5087 in interrupt_check (caller_info=0x555555d635c0 "simworld.cc:5497") at simintr.cc:113
#7  0x0000555555c5ecce in karte_t::step (this=0x55557d02dbc0) at simworld.cc:5497
#8  0x0000555555c752ab in karte_t::interactive (this=0x55557d02dbc0, quit_month=2147483647) at simworld.cc:11232
#9  0x0000555555bf31f2 in simu_main (argc=4, argv=0x7fffffffd978) at simmain.cc:1597
#10 0x0000555555c82938 in sysmain (argc=4, argv=0x7fffffffd978) at sys/simsys.cc:1094
#11 0x0000555555d11765 in main (argc=4, argv=0x7fffffffd978) at sys/simsys_s2.cc:1113
(gdb) info local
pl = 0x55555570980a <weg_t::wear_way(unsigned int)+132>
k = {x = 2106, y = 1967}
ok = 255
```
Seems the same

### Backtrace 3(c)

```c++
Thread 1 "simutrans-exten" hit Breakpoint 3, vehicle_base_t::leave_tile (this=0x7fff30092fa0) at vehicle/vehicle.cc:242
242                     dbg->error("vehicle_base_t::leave_tile()","'typ %i' %p could not be removed from %d %d", get_typ(), this, get_pos().x, get_pos().y);
(gdb) bt
#0  vehicle_base_t::leave_tile (this=0x7fff30092fa0) at vehicle/vehicle.cc:242
#1  0x0000555555cb49f6 in private_car_t::hop (this=0x7fff30092fa0, to=0x5555a1e0c908) at vehicle/simroadtraffic.cc:1343
#2  0x0000555555cb9b3a in vehicle_base_t::do_drive (this=0x7fff30092fa0, distance=7392) at vehicle/vehicle.cc:334
#3  0x0000555555cb10a1 in private_car_t::sync_step (this=0x7fff30092fa0, delta_t=101) at vehicle/simroadtraffic.cc:543
#4  0x0000555555c5a1e7 in karte_t::sync_list_t::sync_step (this=0x55557d0332c0, delta_t=101) at simworld.cc:4246
#5  0x0000555555c5a454 in karte_t::sync_step (this=0x55557d02dbc0, delta_t=101, do_sync_step=true, display=true) at simworld.cc:4319
#6  0x0000555555be5087 in interrupt_check (caller_info=0x555555d6357c "simworld.cc:5423") at simintr.cc:113
#7  0x0000555555c5e9a9 in karte_t::step (this=0x55557d02dbc0) at simworld.cc:5423
#8  0x0000555555c752ab in karte_t::interactive (this=0x55557d02dbc0, quit_month=2147483647) at simworld.cc:11232
#9  0x0000555555bf31f2 in simu_main (argc=4, argv=0x7fffffffd978) at simmain.cc:1597
#10 0x0000555555c82938 in sysmain (argc=4, argv=0x7fffffffd978) at sys/simsys.cc:1094
#11 0x0000555555d11765 in main (argc=4, argv=0x7fffffffd978) at sys/simsys_s2.cc:1113
```

I think we have a pattern here. Let's remove break point 3.

### Backtrace 2(a)

This one took a little while longer (22 in-game minutes of 64 seconds each) to show up.

```c++
Thread 1 "simutrans-exten" hit Breakpoint 2, obj_t::~obj_t (this=0x7fff340a04a0, __in_chrg=<optimised out>) at obj/simobj.cc:93
93                      dbg->warning("obj_t::~obj_t()","couldn't remove %p from %d,%d,%d",this, pos.x , pos.y, pos.z);
(gdb) bt
#0  obj_t::~obj_t (this=0x7fff340a04a0, __in_chrg=<optimised out>) at obj/simobj.cc:93
```

Frame 0 follows the usual failed call to `gr->obj_remove(this)`. 

```c++
#1  0x0000555555c91a56 in vehicle_base_t::~vehicle_base_t (this=0x7fff340a04a0, __in_chrg=<optimised out>) at vehicle/../vehicle/vehicle.h:62
```

This is just the line number for the vehicle class.

```c++
#2  0x0000555555caf165 in road_user_t::~road_user_t (this=0x7fff340a04a0, __in_chrg=<optimised out>) at vehicle/simroadtraffic.cc:66
```

This line number looks wrong, perhaps due to preprocessor stuff around `INLINE_OBJ_TYPE` or because of overloading.

```c++
#3  0x0000555555cb07a7 in private_car_t::~private_car_t (this=0x7fff340a04a0, __in_chrg=<optimised out>) at vehicle/simroadtraffic.cc:431
#4  0x0000555555cb07f8 in private_car_t::~private_car_t (this=0x7fff340a04a0, __in_chrg=<optimised out>) at vehicle/simroadtraffic.cc:431
```

This line follows:	

```c++
// just to be sure we are removed from this list!
	if(time_to_life>0) {
		welt->sync.remove(this);
	}
```

That's NOT our old friend `objlist.remove()`, but the `sync` list of sync-steppable objects (whatever that means). `sync` seems to be an object of type `sync_list_t` so there's no possibility of running out of space here. It ultimately seems to be `vector_tpl` vector.

```c++
#5  0x0000555555c5a220 in karte_t::sync_list_t::sync_step (this=0x55557d0332c0, delta_t=100) at simworld.cc:4251
```

The first bit of interesting logic I see in that call stack is `simworld.cc:4251`, which is as follows:

```c++
void karte_t::sync_list_t::sync_step(uint32 delta_t)
{
	sync_step_running = true;
	currently_deleting = NULL;

	for(uint32 i=0; i<list.get_count();i++) {
		sync_steppable *ss = list[i];
		switch(ss->sync_step(delta_t)) {
			case SYNC_OK:
				break;
			case SYNC_DELETE:
				currently_deleting = ss;
				delete ss;
				currently_deleting = NULL;
				/* fall-through */
			case SYNC_REMOVE:
				ss = list.pop_back();
				if (i < list.get_count()) {
					list[i] = ss;
				}
		}
	}
	sync_step_running = false;
}
```

The line in question is `delete ss`. So it would be interesting to know how the privatecar's state machine gets to SYNC_DELETE.

```c++
#6  0x0000555555c5a454 in karte_t::sync_step (this=0x55557d02dbc0, delta_t=100, do_sync_step=true, display=false) at simworld.cc:4319
#7  0x0000555555c74baf in karte_t::interactive (this=0x55557d02dbc0, quit_month=2147483647) at simworld.cc:11159
#8  0x0000555555bf31f2 in simu_main (argc=4, argv=0x7fffffffd978) at simmain.cc:1597
#9  0x0000555555c82938 in sysmain (argc=4, argv=0x7fffffffd978) at sys/simsys.cc:1094
#10 0x0000555555d11765 in main (argc=4, argv=0x7fffffffd978) at sys/simsys_s2.cc:1113
(gdb) info local
k = {x = 32767, y = 0}
gr = 0x5555a1e523c8
gr = <optimised out>
k = <optimised out>
gr = <optimised out>```
```
When the breakpoint line ran, the log message was (as expected):

```
Warning: obj_t::~obj_t():       couldn't remove 0x7fff340a04a0 from 2106,1967,15
```

`get_boden_from_obj` again returned NULL as expected. 

### Backtrace 1

This was unexpected! The breakpoint occurred when I clicked to open ~~a tram Schedule window to change a tram schedule~~ the Convoy Window of a stuck tram.

```c++
Thread 1 "simutrans-exten" hit Breakpoint 1, float32e8_t::operator/ (this=0x7fffffff9300, x=...) at utils/float32e8_t.cc:506
506                             dbg->error("float32e8_t::operator / (const float32e8_t & x) const", "Division by zero in: %.9G / %.9G", this->to_double(), x.to_double());
(gdb) bt
#0  float32e8_t::operator/ (this=0x7fffffff9300, x=...) at utils/float32e8_t.cc:506
#1  0x0000555555ccc040 in convoy_t::calc_max_speed (this=0x5555d2f88048, weight=...) at convoy.cc:236
```

This file is new to me. A comment explains: "convoy_t: common collection of properties of a convoi_t and a couple of vehicles which are going to become a convoy_t. While convoi_t is involved in game play, convoy_t is the entity that physically models the convoy."

This line is doing some deep maths that I don't understand to correctly model convoy max speed. 

```c++
#2  0x000055555582bf31 in lazy_convoy_t::calc_max_speed (this=0x5555d2f88048, weight=...) at gui/components/../../convoy.h:533
#3  0x0000555555837da2 in convoi_info_t::update_labels (this=0x555583bda530) at gui/convoi_info_t.cc:597
#4  0x0000555555839356 in convoi_info_t::draw (this=0x555583bda530, pos=..., size=...) at gui/convoi_info_t.cc:872
#5  0x0000555555944305 in display_win (win=0) at gui/simwin.cc:1189
#6  0x0000555555944575 in display_all_win () at gui/simwin.cc:1222
#7  0x0000555555946f10 in win_display_flush (konto=16961818.23) at gui/simwin.cc:1868
#8  0x0000555555be4f49 in intr_refresh_display (dirty=false) at simintr.cc:82
#9  0x0000555555c5a747 in karte_t::sync_step (this=0x55557d02dbc0, delta_t=1600, do_sync_step=false, display=true) at simworld.cc:4371
#10 0x0000555555be5087 in interrupt_check (caller_info=0x555555d634c4 "simworld.cc:5115") at simintr.cc:113
#11 0x0000555555c5d9a4 in karte_t::step (this=0x55557d02dbc0) at simworld.cc:5115
#12 0x0000555555c74bc8 in karte_t::interactive (this=0x55557d02dbc0, quit_month=2147483647) at simworld.cc:11161
#13 0x0000555555bf31f2 in simu_main (argc=4, argv=0x7fffffffd978) at simmain.cc:1597
#14 0x0000555555c82938 in sysmain (argc=4, argv=0x7fffffffd978) at sys/simsys.cc:1094
#15 0x0000555555d11765 in main (argc=4, argv=0x7fffffffd978) at sys/simsys_s2.cc:1113
(gdb) info local
rm = 7319061128734379976
r = {m = 3408203427, e = 11, ms = false}

```
OK, so it's clear that the issue wasn't me opening the schedule window, but the Convoy Window beforehand.

This all seems totally unrelated to the bug that's the topic of this page, so we can move on.

# Explorations

### obj_t::~obj_t()

In my `hp-sauce-2603-dev` branch, the `obj_t::~obj_t(): couldn't remove...` warning is at `/obj/simobj.cc:L93`.

Here's the relevant code

```c++
	// find object on the map and remove it
	grund_t *gr = welt->lookup(pos);
	if(!gr  ||  !gr->obj_remove(this)) {
		// not found? => try harder at all map locations
		dbg->warning("obj_t::~obj_t()","couldn't remove %p from %d,%d,%d",this, pos.x , pos.y, pos.z);

		// first: try different height ...
		gr = welt->access(pos.get_2d())->get_boden_von_obj(this);
		if(gr  &&  gr->obj_remove(this)) {
			dbg->warning("obj_t::~obj_t()",
				"removed %p from %d,%d,%d, but it should have been on %d,%d,%d",
				this,
				gr->get_pos().x, gr->get_pos().y, gr->get_pos().z,
				pos.x, pos.y, pos.z);
			return;
		}

		// then search entire map
		koord k;
		for(k.y=0; k.y<welt->get_size().y; k.y++) {
			for(k.x=0; k.x<welt->get_size().x; k.x++) {
				grund_t *gr = welt->access(k)->get_boden_von_obj(this);
				if (gr && gr->obj_remove(this)) {
					dbg->warning("obj_t::~obj_t()",
						"removed %p from %d,%d,%d, but it should have been on %d,%d,%d",
						this,
						gr->get_pos().x, gr->get_pos().y, gr->get_pos().z,
						pos.x, pos.y, pos.z);
					return;
				}
			}
		}
	}
```

The `~obj.t()` destructor looks up the pointer object's grund_t, and then tries to run `obj_remove(this)`. If it can't it first searches that tile at other heights. If that succeeded, then it would give a warning message ("should have been...") that I never see.

If it hasn't found this object, it then searches the entire map for it, which is obviously bad news, and must be killing the performance of my savegame. Again it should show a warning message ("should have been...") which I never see. So we probably have a *de facto* memory leak.

### vehicle_base_t::leave_tile()

In the same branch, the `ERROR: vehicle_base_t::leave_tile()...` message in in `/vehicle/vehicle.cc:L242`. The function first releases any crossing with the comment: "This needs to be refreshed here even though this value is cached:  otherwise, it can sometimes be incorrect, which could lead to vehicles failing to release crossings.", which is interesting, as I am getting this error on a tile that has a tramline as well a road. Then we get to the most relevant code:

```c++
	// then remove from ground (or search whole map, if failed)
	if(!get_flag(not_on_map)  &&  (gr==NULL  ||  !gr->obj_remove(this)) ) {
```

We take this path if the vehicle does NOT have the `not_on_map` flag AND (it doesn't have a grund OR `obj_remove(this)` returned `false`). The obviously likelihood here is that `obj_remove(this)` is returning false. But let's see the consequences.

```c++
		// was not removed (not found?)
		dbg->error("vehicle_base_t::leave_tile()","'typ %i' %p could not be removed from %d %d", get_typ(), this, get_pos().x, get_pos().y);
		DBG_MESSAGE("vehicle_base_t::leave_tile()","checking all plan squares");
```

That's the message we saw and as with the other warning the game first checks if it's present at a different height...

```c++
		// check, whether it is on another height ...
		const planquadrat_t *pl = welt->access( get_pos().get_2d() );
		if(  pl  ) {
			gr = pl->get_boden_von_obj(this);
			if(  gr  ) {
				gr->obj_remove(this);
				dbg->warning("vehicle_base_t::leave_tile()","removed vehicle typ %i (%p) from %d %d",get_typ(), this, get_pos().x, get_pos().y);
			}
			gr = NULL;
			return;
		}
``` 
but I don't see that warning so that isn't the problem in my game.

```
		koord k;
		bool ok = false;
``` 
Set up some variables.
```c++

		for(k.y=0; k.y<welt->get_size().y; k.y++) {
			for(k.x=0; k.x<welt->get_size().x; k.x++) {
				grund_t *gr = welt->access( k )->get_boden_von_obj(this);
				if(gr && gr->obj_remove(this)) {
					dbg->warning("vehicle_base_t::leave_tile()","removed vehicle typ %i (%p) from %d %d",get_typ(), this, k.x, k.y);
					ok = true;
				}
			}
		}
```
Wow, we also search the whole map for the vehicle. Again, I don't see this warning so the game never finds it.

```c++
		if(!ok) {
			dbg->error("vehicle_base_t::leave_tile()","'%s' %p was not found on any map square!",get_name(), this);
		}`
```

If the vehicle hasn't been found, we should get an error message. But I don't. The log records neither the warning to say the vehicle's been found in the wrong place, nor the warning that it's not been found. That should be impossible. (?? Race condition)

```c++
	}
	gr = NULL;
```

So the vehicle's `gr` is just set as `NULL`. 

### grund_t::obj_remove() and objlist_t::remove()

This is a one-line header function at `/boden/grund.h:L609`:

```c++
bool obj_remove(const obj_t* obj) { return objlist.remove(obj); }
```

Just a wrapper for `objlist_t::remove()`.

This is declared at `/dataobj/objlist.h:L89` as `bool remove(const obj_t* obj)`. It's next to `add()` which notes "This routine will automatically obey the correct order of things during insertion.", which suggests that objlists must be ordered.

The definition is at `/dataobj/objlist.cc:L509` and is short enough to quote in its entirety.

```c++
ool objlist_t::remove(const obj_t* remove_obj)
{
	if(  capacity == 0  ) {
		return false;
	}
```

`capacity` is an `uint8` member variable, the "Number of items which can be stored without expanding // zero indicates empty list!". While looking up this I came across another `uint8` member variable `top`, which is "0-based index of the next free entry after the last element
therefore also the count of number of items which are stored". Hmm. The max value of uint8 is 255, which is not a lot of for a road serving a factory with 48,000 commuters. But there is mention of expansion, so maybe objlists can be stacked or something.

So that path dealt with the situation where the tile has no objects and so there's nothing to be removed.

```c++
	else if(  capacity == 1  ) {
		if(  obj.one == remove_obj  ) {
			obj.one = NULL;
			capacity = 0;
			top = 0;
			return true;
		}
		return false;
	}
```

If the capacity is exactly one, there's a special pointer it (see next subsection), and `capacity` and `top` are set to zero. If the capacity is 1 and the special variable hasn't been set then the removal fails, so that's theoretically possible (though unlikely?) in my bug.

```c++
	// we keep the array dense!
	for(  uint8 i=0;  i<top;  i++  ) {
		if(  obj.some[i] == remove_obj  ) {
			// found it!
```

So we iterate through the array `some` until we find it.

```c++

			top--;
			while(  i < top  ) {
				obj.some[i] = obj.some[i+1];
				i++;
			}
			obj.some[top] = NULL;
			return true;
		}
	}
```

If so, we reduce `top` by one. Then we move all the objects (above the one we found) down one place, and set the previous highest entry to NULL. If so, object removal succeeded.

```c++
	return false;
}
```

Otherwise removal failed.

### Understanding objlists

The heeader explains: 
```
 * All things including ways are stored in this structure.
 * The entries are packed, i.e. the first free entry is at the top.
 * To save memory, a single element (like in the case for houses or a single tree)
 * is stored directly (obj.one) and capacity==1. Otherwise obj.some points to an
 * array.
 * The objects are sorted according to their drawing order.
 * ways are always first.
 */
```

#### Conclusion

Objlists indeed seem to be limited to 255 objects, which isn't enough for a Car Factory access road. Does the game check for capacity, either in general and specifically when adding private cars?.

In general,perhaps. `objlist_t::add()` has these lines:

`c++
	if(top>=capacity  &&  !grow_capacity()) {
		// memory exceeded
		return false;
	}
`c++

This check is passed if the number of items (in our bug presumably 255) exceeds capacity and grow_capacity() fails to work. 

NB: There is also an `obj_list_t::intern_add_moving()` "for citycars and the like ..." so this might bypass `add()`.... Need to find the actual path....

# Error messages

```c++
Warning: obj_t::~obj_t():	couldn't remove 0x7abf7c2d0150 from 2106,1967,15
ERROR: vehicle_base_t::leave_tile():	'typ 65' 0x7abf98199030 could not be removed from 2106 1967
For help with this error or to file a bug report please see the Simutrans forum:
https://forum.simutrans.com
```
Repeated thousands of times. This is the access tile for the 48,000 employee car factory.

I am also starting to get division by zero errors for the first time today....

```c++
ERROR: float32e8_t::operator / (const float32e8_t & x) const:   Division by zero in: 85265.625 / 0
```

