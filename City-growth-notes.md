*Read this page in sections from bottom to top*

Quick link: [Neroden's city limits thread](https://forum.simutrans.com/index.php/topic,12171.msg120080.html#msg120080)

# TODO: Replacing reset_city_borders()

I have replaced it for newcitybuildings. It works for city generation, but I still need to assess and if appropriate replace
* bau_spezial thingy
* bridges and roads built by build()
In both cases it's probably best to check for overlapping before anything is built.


# City limits testing

## Logging test 26-03-12
I tested the city limits check using the `CityGrowthObs 22-05` map and logging. I used the public player +100 tool to grow Tansyth and it expanded southwards into Y meridian 61, which was already occupied by Winenington which is entirely to Tansyth's south. The logging showed variations on "Warning: stadt_t::enlarge_city_borders(direction):      Enlarge borders check at (83,0) did not find a city" all the way up to "Warning: stadt_t::enlarge_city_borders(direction):      Enlarge borders check at (193,0) did not find a city". So 83 to 193 are the correct X-co-ordinates, but the Y co-ordinate is 0, which is totally wrong; I don't know whether it comes from NULL or if it's it's because it's (lo.x-1), i.e. Tansyth's northern border happens by chance to be at (x,1).

At this point, Winengington's LO top left corner included tile (120,59), top right was (160,59) on a football field, bottom left was (120,108) and therefore UR bottom right was (160,108).

I then expanded Winenington and it expanded westwards, not wholly into Tansyth, but there's still overlap. This time the logging started with three tiles that found Tansyth. (161,59) must have blocked eastwards expansion. (119,59) must have blocked westwards. (120,58) must have blocked northwards. Then tests of (120,109) to (160,109) did not find a city, so we rightly expanded southwards. Then we checked those same tiles AGAIN and passed. Then we were blocked by the same three tiles as before, in the same order. Then we again checked southwards without difficulty. Then (120,58) found Tansyth blocking northward. Then another southwards test of 109, then the same three tiles in the same order. Then a new southwards check of Y meridian 110 which passed, then those three failed, then 110 passed again, then those three failed, then 111 passed for another southwards expansion. Then we got found Tansyth but this time only at (119,59) and (120,58). Again 111, then those again, then 111 again, then 112, then the usual three, and I now starting to realize there was a lot of checks. After more cycles of the usual three and 112, a check of (120,113) found Nether Cigenton blocking expansion southwards. We then went round these four tiles, blocking expansion in all directions. But there wasn't a regular pattern (because it's random which direction we try).

But after many such checks, there's suddenly a change. Looking at the map, I see that Winengington has expanded into meridian 119 and Tansyth has inexplicably expanded south into 115. I wasn't even increasing Tansyth but maybe it did so of its own accord. Somebody checks (118,59), then (119,58). Why are we no longer checking (119,59), which the UI reports as Tansyth? W'ton has expanded into 119. That should be impossible. (118,59) is reported as Tansyth too by both logging and UI. And when W'ton expanded into 119, it didn't test the full range of 119 tiles, i.e. (119, (60, 70, 80....)). Why one earth not??

I wonder if it's in these lines:

```c++
		if (found_city && found_city != this) {
			// We'd be expanding into another city.  Don't!
			return false;
		}
```

When we find Tansyth, `found_city` is a pointer, so the first part evaluates TRUE. The `found_city` isn't a pointer to Winenington, so shouldn't be the pointer to it, so this evalates TRUE. TRUE AND TRUE = TRUE so we return FALSE.

I think I'm going to have to check the maths of the switch.....

**Alternatively, is it because this code is never called when a city expands by means of bridges?**

## Debugger test 26-03-13-1700

I have just run a test in gdb with breakpoints set on both versions of enlarge_city_borders() and build_bridge(). They caught a correctly failed northwards expansion by Tansyth. But the UI shows a Tansyth southwards expansion that wasn't caught by the breakpoints!!! Either I somehow botched the test (reset the breakpoints??) or there is another code path that I've not found at all.

## Debugger test 26-03-15 1500

We are looking for a backtrace that isn't from `enlarge_city_borders()`.

This appears to be one, that I already spotted last week.
```c++
#0  stadt_t::reset_city_borders (this=0x55557e709c60) at simcity.cc:1621
#1  0x0000555555b5cade in stadt_t::build_city_building (this=0x55557e709c60, k=..., new_town=false, map_generation=false) at simcity.cc:4537
#2  0x0000555555b61fa5 in stadt_t::build_road (this=0x55557e709c60, k=..., player_=0x0, forced=false, map_generation=false) at simcity.cc:5503
#3  0x0000555555b4e411 in stadt_t::maybe_build_road (this=0x55557e709c60, k=..., map_generation=false) at simcity.cc:771
#4  0x0000555555b62b85 in stadt_t::build (this=0x55557e709c60, new_town=false, map_generation=false) at simcity.cc:5656
#5  0x0000555555b570af in stadt_t::step_grow_city (this=0x55557e709c60, new_town=false, map_generation=false) at simcity.cc:3151
#6  0x0000555555b55933 in stadt_t::change_size (this=0x55557e709c60, delta_citizen=100, new_town=false, map_generation=false) at simcity.cc:2660
#7  0x0000555555c12c65 in tool_change_city_size_t::work (this=0x555581f572b0, pos=...) at simtool.cc:2261
#8  0x0000555555995134 in nwc_tool_t::do_command (this=0x555556dcc690, welt=0x55557b97ef60) at network/network_cmd_ingame.cc:1391
#9  0x0000555555c6ef0a in karte_t::interactive (this=0x55557b97ef60, quit_month=2147483647) at simworld.cc:10933
#10 0x0000555555bee616 in simu_main (argc=4, argv=0x7fffffffd998) at simmain.cc:1597
#11 0x0000555555c7cdee in sysmain (argc=4, argv=0x7fffffffd998) at sys/simsys.cc:1094
#12 0x0000555555d0b3cb in main (argc=4, argv=0x7fffffffd998) at sys/simsys_s2.cc:1112
```
The building that caused this is at (81,54). It seems likely that this might be bridge-related: 
<img width="796" height="709" alt="image" src="https://github.com/user-attachments/assets/c37d994f-1200-493c-9ce0-c319da8ca3b3" />
And that's confirmed by the trace to simcity.cc:5503, which is in a section of code headed "// try to build a house near the bridge end". The bridge itself it on the old border meridian; it's the road tile beyond it that breaches the border and forces the recalc. But probably the bridge shouldn't have been built at all. I am guessing that this special code is because the house_rules don't cope well with bridges, but there are no explanatory comments.

Adding a borders check to line 5502 would probably be sufficient to see what the effects are.

## Debugger test 26-03-05 1900

We are still looking for changes to city limits (`((lo != new_lo) || (ur != new_ur))`)  that aren't from enlarge_city_borders(), by manually enlarging `CityGrowthObs <DATE>.sve`'s Tansyth with the public player.

#### Backtrace showing mystery growth in ur
```c++
#0  stadt_t::reset_city_borders (this=0x55557e70cfb0) at simcity.cc:1621
#1  0x0000555555b5cade in stadt_t::build_city_building (this=0x55557e70cfb0, k=..., new_town=false, map_generation=false) at simcity.cc:4537
#2  0x0000555555b62d91 in stadt_t::build (this=0x55557e70cfb0, new_town=false, map_generation=false) at simcity.cc:5680
#3  0x0000555555b570af in stadt_t::step_grow_city (this=0x55557e70cfb0, new_town=false, map_generation=false) at simcity.cc:3151
#4  0x0000555555b55933 in stadt_t::change_size (this=0x55557e70cfb0, delta_citizen=100, new_town=false, map_generation=false) at simcity.cc:2660
#5  0x0000555555c12ca1 in tool_change_city_size_t::work (this=0x7ffef0051910, pos=...) at simtool.cc:2261
#6  0x0000555555995134 in nwc_tool_t::do_command (this=0x5555564d2290, welt=0x55557b9785f0) at network/network_cmd_ingame.cc:1391
#7  0x0000555555c6ef46 in karte_t::interactive (this=0x55557b9785f0, quit_month=2147483647) at simworld.cc:10933
#8  0x0000555555bee652 in simu_main (argc=4, argv=0x7fffffffd988) at simmain.cc:1597
#9  0x0000555555c7ce2a in sysmain (argc=4, argv=0x7fffffffd988) at sys/simsys.cc:1094
#10 0x0000555555d0b407 in main (argc=4, argv=0x7fffffffd988) at sys/simsys_s2.cc:1112
```

`lo` is unchanged, but `new_ur` is (193,60) as opposed to (194,60) for `ur`. It's definitely Tansyth, which means `ur` is moving in the wrong direction, westwards, getting smaller. Looking at the log shows that (193,60) was the original value, so something seems to have accidentally bumped up `ur`. Moving up a frame get us the tile `pos`, which is  (87,12,3), i.e. nowhere near the border that's resetting. Very odd. Going up another frame to `build()` shows that the `candidates` `count` is 846, which is vastly more than I expected. `try_nr = 0` and `num_enlarge_tries = 3`. 

Looking at the UI, the bottom right corner is (193,60) as expected. I am absolutely baffled what has set `ur` up to (194,60). There are no citybuildings in this part of the map on the 194 meridian. 

We will try to watch `ur` using a watchpoint. The memory location for a city `ur` is reported to be `0x55557e70d038`, but initially we can't watch this because it reports as a constant. Seems that we have to the watchpoint as a pointer, `*0x55557e70d038`.

#### Backtrace: Another mysterious change

```c++
#0  stadt_t::reset_city_borders (this=0x55557e70cfb0) at simcity.cc:1621
#1  0x0000555555b5cade in stadt_t::build_city_building (this=0x55557e70cfb0, k=..., new_town=false, map_generation=false) at simcity.cc:4537
#2  0x0000555555b61fe0 in stadt_t::build_road (this=0x55557e70cfb0, k=..., player_=0x0, forced=false, map_generation=false) at simcity.cc:5503
#3  0x0000555555b4e411 in stadt_t::maybe_build_road (this=0x55557e70cfb0, k=..., map_generation=false) at simcity.cc:771
#4  0x0000555555b62bc1 in stadt_t::build (this=0x55557e70cfb0, new_town=false, map_generation=false) at simcity.cc:5656
#5  0x0000555555b570af in stadt_t::step_grow_city (this=0x55557e70cfb0, new_town=false, map_generation=false) at simcity.cc:3151
#6  0x0000555555b55933 in stadt_t::change_size (this=0x55557e70cfb0, delta_citizen=100, new_town=false, map_generation=false) at simcity.cc:2660
#7  0x0000555555c12ca1 in tool_change_city_size_t::work (this=0x55558382f2c0, pos=...) at simtool.cc:2261
#8  0x0000555555995134 in nwc_tool_t::do_command (this=0x555556ec3d20, welt=0x55557b9785f0) at network/network_cmd_ingame.cc:1391
#9  0x0000555555c6ef46 in karte_t::interactive (this=0x55557b9785f0, quit_month=2147483647) at simworld.cc:10933
#10 0x0000555555bee652 in simu_main (argc=4, argv=0x7fffffffd988) at simmain.cc:1597
#11 0x0000555555c7ce2a in sysmain (argc=4, argv=0x7fffffffd988) at sys/simsys.cc:1094
#12 0x0000555555d0b407 in main (argc=4, argv=0x7fffffffd988) at sys/simsys_s2.cc:1112
(gdb) info local
new_lo = {x = 83, y = 1}
new_ur = {x = 193, y = 60}
```

The new building is at (83,56,1). Seems to be triggered by a bridge end at (83,55,1). [EDIT: Now I can see the map, I can see that (83,56) would not have triggered an expansion, but there's indeed a bridge end at (83,55) and it also creates a road at (82,55). That road probably triggers the expansion, but now shows in the UI as Open Countryside because it's not in the vector of citybuildings used by recalc_city_size() to redefine the borders.] Candidates count is again huge at 564 despite much building since the last backtrace. The change that's triggered the backtrace is another change putting `lo` at (83,0) when it should be (83,1). Again it's been inexplicably changed in the wrong direction, making the city smaller. Let's set a watchpoint on `lo` too, it's `*0x55557e70d034`.

#### The east is read

`ur` was altered by an eastwards expansion to (194,60), which is all fine and dandy: it's an expected result of growing the city and there's no overlapping. 

Then there was an attempted southwards expansion, which correctly failed at (120,61) when it found Winenington. Another eastwards expansion into 195 was then fine and dandy.

#### Backtrace

```c++
#0  stadt_t::reset_city_borders (this=0x55557e70cfb0) at simcity.cc:1621
#1  0x0000555555b5cade in stadt_t::build_city_building (this=0x55557e70cfb0, k=..., new_town=false, 
    map_generation=false) at simcity.cc:4537
#2  0x0000555555b62d91 in stadt_t::build (this=0x55557e70cfb0, new_town=false, map_generation=false)
    at simcity.cc:5680
<snip>
new_lo = {x = 83, y = 1}
new_ur = {x = 193, y = 60}
```

We then reset back down to 193. It's like the previous expansions did nothing. So now I wonder what called `enlarge_city_borders()` for those previous expansions and why.... Anyway this reset was triggered by building at (83,7,1).

There's then a *second* call to reset_city_borders() while apparently building the same tile, also from line 4537. Nigh-identical backtrace. Ah, reset_city_borders() set `ur` to its existing value.

Then the `lo` breakpoint is triggered by a westwards expansion to (82,1), which is fine and dandy. I just wish the game was run long enough for me to see the map....

#### Conclusions 
We repeatedly get borders expansions, but when a citybuilding is built, the reset_city_buildings pulls the border back in again to the existing boundaries. This seems like a design flaw. We'll never get any expansions to survive because of the resets. Why are we resetting?

These changes were introduced by Neroden in c1f77a1, which removed the has_low_density code path for cities which had limits well beyond their urban area. This orphaned the `min_building_density` setting, and looking at it in simcity.cc:cityrules_init():L860, I find these pertinent comments by James Petts:

> // NOTE: This parameter is disused at present following Neroden's change in the building code as of July 2013.
> // This has the result that cities are all square on flat terrain, which is unfortunate.

#### Next steps

We need to temporarily stop the yo-yoing of the city limits where they are expanded by the enlarge_city_borders() but then shrunk by reset_city_limits() every time there's a new citybuilding. The issue isn't the waste of CPU cycles, but the facts that (a) we get square cities as a result and (b) I can't use watchpoints to find the code that's causing cities to overlap because the yo-yoing spams `lo` and `ur` with changes.

So either comment out the simcity.cc:???4537 call to reset_city_limits(), or out of an abundance of safety, run a check to make sure that the new building's `get_city() == this`.

But we can't lose reset_city_limits() completely as it's vital for loading games.

I still need to study and probably analyse there the bridge-end code that's likely causing overlaps, as in *Another mysterious change* above.

# stadt_t::enlarge_city_borders(ribi_t::ribi direction)

Neroden explains:
 * Expand the city in a particular direction
 * North, south, east, and west are the only choices
Return true if it is OK for the city to expand to these borders,
 * and false if it is not OK
 * It is not OK if it would overlap another city

Testing shows the intention of that last line is not respected at present.

We declare `koord` variables `new_lo, new_ur, test_first, test_stop, test_increment`. Remember, `lo` is the top left of the city limits and `ur` is the bottom right.

Then a `switch` performs the same set of calculations with the necessary permutations of x and y for each cardinal direction. Let's use `ribi_t::north` as the example.

### E.g. prepare to test northwards
* The `new_lo` is one Y co-ordinate lower than than the old one.
* The `new_ur` is unchanged.
* `test_first` is the actual tile that's `new_lo`.
* `test_stop` is one tile east of the X co-ordinate of `new_ur`, i.e. the tile one northeast of the previous top *right* corner of the city limits.
* `test_increment` is one X tile.

If no direction is picked, then we return `false` from the function because "This is not allowed".

### Test for map edge
Then we call welt->is_within_limits() for the top left and bottom right corners, and if that fails, we return `false`. Neroden helpfully explains: "Expansion would take us outside the map. Note that due to the square nature of the limits, we only need to test opposite corners".

### Test for other cities

And adds: "Now check a row along that side to see if it's safe to expand"

There's a `for` loop which starts by setting the `test` co-ordinate as `test_first`,and continues until `test` == `test_stop`, by adding `test_increment` to `test`, which in the Northwards example moves us through the tiles that we'd expand into.

The pointer `found_city` is created by calling `welt->access(test)->get_city()`.

`planquadrat_t::access()` isn't documented at all, but apparently returns a pointer to a tile (`planquadrat_t`) when passed its co-ordinates. Note that that this is an abstract tile, regardless of Z-height, whether it's land or sea, etc.

`planquadrat_t::get_city()` returns a pointer to the city of a tile, if the tile belong to a city. There is no NULL handling here, so presumably this member variable is set NULL at initialization of appropriate.

If the pointer `found_city` is TRUE AND `found_city` is not the same as this city (which should be impossible anyway?),then we return `false` from this function.

So the cause of overlapping cities shouldn't be here. Except that testing shows unambiguously that you __can__ expand cities into tiles occupied by existing cities with the public player. Something is not right here.

Testing also shows that you can found new cities in existing cities, which might exacerbate the problem?

### Move corners and mark tiles

"OK, it's safe to expand in this direction.  Do so." by changing the corners and marking "the tiles as owned by this city" using a for loop that proceeds just like the previous test.

# stadt_t::enlarge_city_borders()

This is a private function returning a Boolean. Comments by Neroden explain: 

* "Enlarges city borders (after being unable to build a building, before trying again)"
* "Returns false if there are other cities on all four sides".
* "Attempts to expand by one tile on one (random) side."
* "Refuses to expand off the map or into another city."
* "Returns false in the case of failure to expand."

"First, pick a direction, randomly", by randomly choosing `offset_i` (I think this is between 0 and 4? seems odd) and then using a `for` loop to cycle through them and pick one using modular arithmetic.

Then we call the overloaded function stadt_t::enlarge_city_borders(direction), which has a different signature because it takes a cardinal direction as a parameter.

If that functions succeeds we return `true`, otherwise `false`.

# stadt_t::build()

This is the key function controlling city growth. It's called by `step_grow_city()` if city growth conditions are met (those are out of scope for this analysis) and in my relocation branch it's directly called by `step()` if the city has workers or jobs needing to be relocated.

The signature is `void stadt_t::build(bool new_town, bool map_generation)` joined in my branch by `bool relocation`.

First it gets Settings (as `s`), to see whether to take a path for the `quick_city_growth` algorithm inherited from Standard. We'll skip that as we aren't changing it.

## Renovation 
After this we begin the renovation section.

### Initialization

We initialize a large number of variables, several of which are based on settings in `city_rules.tab` and `simuconf.tab`:
* `c` as the `koord` for the centre of the city
* `maxdist` is the Manhattan distance between the centre of the city and one of the corners of the city limits (the circumradius).
  * If the optional setting `proportional_renovation_radius` is off, and `maxdist` is larger than the static `renovation_range`, then `maxdist` is reduced to the latter. 
  * If `proportional_renovation_radius` is turned on, and then `maxdist` is reset as a percentage of the circumradius; the exact percentage varies by whether it's a Village, City or Capital. In pak128.Britain-Ex [the values are 70, 50, 33](https://github.com/jamespetts/simutrans-pak128.britain/blob/e36ec2321681baa06654be06e4b169965c0beec9/config/cityrules.tab#L52).
* `pop` is the city population. NB this is obtained from `get_city_population()`, which uses `city_history_month[0][HIST_CITIZENS]`, which is calculated using `get_adjusted_population`, not the `bev` measure of population inherited from Standard. 
* `renovations_count` controls "how many buildings will be renovated in one step". It can be initialized in two different ways, depending on `renovation_influence_type`:
  * Type 1 uses a value set by `renovation_city_size_count` depending on whether this is a Village, City or Capital.
  * Type 2 can itself be set in two ways depending on whether the `pop` is less than `renovation_count_increase_every` setting. This is used in pak128.Britain-Ex with a value of 3333, so let's substitute that number.
    * If the `pop` is less than 3333 , then `renovation_count` is 1.
    * If the `pop` is more than 3333, then there are two paths:
      * If (`pop` / 3333) is greater than the magic number 5 (`renovation_count_maximum`), then we use 5. So this applies for cities of 16,666 and higher, which is not a lot in Extended.
      * If (`pop` / 3333) < 5, then use `renovation_count` is (`pop` / 3333).

### Irrelevant iterations

There some code to "Ensure that enough iterations are performed". `renovations_try` is "how many iterations do we want to perform before giving up attempting to renovate buildings". It's 25 in our pakset. If `renovations_count` is higher than `renovations_try`, we then `renovations_try` is increased, but this will never happen in pak128.Britain-Ex, because 5 can never exceed 25. 

### Main renovations loop prep

Zero-initialize `was_renovated` and `try_nr` and check that the city does have at least one building.

Then perform a very important random check using `renovation_percentage`, which is our pakset is 20. Our `cityrules.tab` explains this is the :
```
chance for renovation versus new building (bigger number => less sprawling)
# Note: the rougher the desired landscape, the lower that this number should be.
#
# With low minimum_building_density, must raise renovation_percentage to avoid sprawl
```
If we fail this check, then `build()` continues (oddly) with the main renovations loop clean-up section. 

### Main renovations loop
The loop will run until 
a. we have `renovations_count` (1-5) buildings and we have tried less than `renovations_try` (25) times. The code uses the postfix increment operator `try_nr++` so a loop is counted at the start, without explicitly incrementing `try_nr` in the body of the loop.
b. in my branch only, as long as either
  * `relocation` is not set or
  * the city has a positive value for `relocated_adjusted_population`/`_jobs`.

We "try to find a non-player owned building" by initializing a `gebaude_t* building pointer `gb` to one of the city's existing buildings. `pick_any` is used, so I don't think there's any weighting. Let's call this the old building.

Then we "Check if the building is actually one eligible for renovation". 
* As a preliminary, we initialize `gb_type` as the `btype` (building type) of the old building.
* We check that it's a RES/COM/IND (RCI) building and if not, `continue` to the next iteration. This counts as an iteration because of the postfix increment operator in the `while`-condition.
* We then "Apply per-type percentage modifiers to renovation_range, larger values for commercial and especially industrial buildings to fall into the radius in which renovation is possible" if the `split_renovation_ranges` setting is enabled. This adjusts `maxdist` by a percentage based on the `cityrules.tab` values. For our pakset these are 
  * renovation_range_res = 160
  * renovation_range_com = 100
  * renovation_range_ind = 200
  * This means, for example, that any Village industry is eligible for renovation.
* We then get the building's Manhattan distance from the city's central co-ordinate (`c`) and if it's further than `max_dist`, then we `continue` (thereby using up an iteration).
* Next we "Check how far the building is from the city centre, if renovation_distance_chance is 1 [which it is in our pakset] the further from the centre the smaller the chance of successful renovation". I haven't studied this `distance_rate` mechanic as it's maths and my interests are elsewhere.
* If the building isn't owned by a player, and it's close enough to the city centre to pass a random check based on `distance_rate`, then we call `renovate_city_building()` to process the actual renovation and increment the count of renovated buildings (`was_renovated`). 

### Main renovations loop clean-up

If a building `was_renovated`, or the Quick City Growth system was used, then we exit the function here.

## Enlargement

We begin by setting `num_enlarge_tries` at the magic number of 4,

### Main enlargement loop

This is a `do...while...` loop.

#### Candidates

"Firstly, determine all potential candidate coordinates" by creating a vector, `candidates`, big enough to contain all the city's tiles. Then fill it by `for` loops through all tiles(Y is outer, X is inner), starting at the top left. 

Let's check the maths of this. Let's say out city has `lo`=(10,10) and `ur`=(20,20). Then the number of candidates = (20-10+1=11)*(20-10+1=11)=121. So yes, it's really all tiles, not the just the ones on the edge of the city.

We exclude any tiles on the map border, either because X is 0, Y, is 0, or because the tile 1 to the southeast fails `is_within_limits()`. (Quick testing suggests that any tile adjacent to the map edge might be excluded?). Since "checks only make sense on empty ground", we get a pointer to the map floor ground via `welt->lookupkartenboden()` and if there's no such pointer or the ground fails `ist_natur()`, we exclude this tile too.

#### Inner construction loop

Confusingly, this is a `while` loop inside the outer `do...while...` loop.

This inner loop proceeds "until all candidates are exhausted or until we find a suitable location to build road or city building".

We randomly choose one of the tiles from `candidates` using `simrand()`.

*Build a road if the conditions are right*

Then we use an if-check call `stadt_t::maybe_build_road()` to decide whether to build the road. Without doing a full analysis, them seems to `check_nearby_runways` to avoid these, and then randomly picks one of the road rules (from `cityrules.tab`?). It then calls `build_road()` and if that succeeds, returns `true`, otherwise `false`. If the road was built, we exit not just the loops but the whole function.

*Build a house if the conditions are right*

There is then a comment "not good for road => test for house". I think this is misleading, and we are actually considering any citybuilding here. So we `check_nearby_runways()` and if that fails, we remove this tile as a candidate. Otherwise we compare this tile to the requirements of the `house_rules` taken from cityrules.tab using `bewerte_hause()` ("evaluate house" i.e. citybuilding) and if we find something suitable, call `build_city_building` and build a citybuilding here. If we succeed, then we exit not just the loops but the whole `build()` function.

*Handle failure*

If we couldn't build a road or a citybuilding, then we remove this tile from the list of candidates and proceed to the next iteration of the inner `while` loop.

#### Enlarge city limits

Neroden then explains: "Oooh.  We tried every candidate location and we couldn't build. Admittedly, this may be because percentage-distribution_weight rules told us not to.) Anyway, if this happened, enlarge the city limits and try again."

We call enlarge_city_borders(). 

If that failed (!could_enlarge), we set `num_enlarge_tries = 0". Neroden explains in his imitable style "Oh boy.  It's not possible to enlarge.  Seriously? I guess we'd better try merging this city into a neighbor (not implemented yet)." I still don't understand this line.

If we succeeded in enlarging the city borders, then we decrement `num_enlarge_tries`.

The outer `do` loop then proceeds to the next iteration, i.e. starting with a new set of `candidates`. 

#### Do...while... condition

The outer do... loop continues `while` `number_enlarge_tries`. So the magic number 4 doesn't seem related to the 4 cardinal directions; it's totally arbitrary.

### Appendix to build(): Co-ordinates

The corners of cities on the map are unhelpfully called `ur` and `lo`. To get the size, we deduct lo from ur in both dimensions. In Simutrans, the origin is oddly in the northwest of the map, so `ur` must be the southeast corner ("unten rechts"?) and `lo` must be the northwest corner ("Links oben"). Added an explanatory comment to the code.

#  stadt_t::bewerte_res_com_ind()

```c++
// find out, what building matches best
void stadt_t::bewerte_res_com_ind(const koord pos, int &ind_score, int &com_score, int &res_score)
```

This function is called by both `build_city_building()` and `renovate_city_building()`.

It will adjust variables which are passed to it by reference (I think that's the right jargon). So ind_score isn't a number which is passed in here, it's a variable in the calling function that will be updated by the results of these calculations.

```c++
{
	koord k;
```
That is the co-ordinates of the tile where we are thinking of building (let's call it the target tile). It's randomly chosen and already checked to avoid town halls etc.
```c++
	ind_score = ind_start_score;
	com_score = com_start_score;
	res_score = res_start_score;
```
The scores are initialized using the RCI_start_score variables. By default these are set in simcity.cc as 0 for ind, -10 for com, and 0 for res. However, they are stored in savegames, and apparently also in simuconf.tab files (as "ind_start_score" etc.). Neither the official Extended config nor pak128.ex-Britain change them.

```c++
	for (k.y = pos.y - 2; k.y <= pos.y + 2; k.y++) {
		for (k.x = pos.x - 2; k.x <= pos.x + 2; k.x++) {
```
The loop checks the tiles in 5x5 square around the target tile. We'll call these candidate tiles.
```c++

			building_desc_t::btype t = building_desc_t::unknown;
```
We initially assume that the building type is a null value.
```c++
			if (const grund_t* gr = welt->lookup_kartenboden(k)) {
```
This checks that the candidate tile is on the map and has a ground suitable for building (not a river, maybe not a slope).
Along the way, it creates a constant pointer `gr` to the ground (`grund_t`) of the candidate tile.
```c++
				if (gebaeude_t const* const gb = obj_cast<gebaeude_t>(gr->first_obj())) {
```
The right-hand side calls `first_obj()` on that pointer `gr`. That function (in grund.h:L602) returns an `obj_t` object from the list of objects on the candidate tile, possibly with an array of flags indicating what kind of object it is. In our case, we hope that the object is a citybuilding, so `obj_cast()` is used to convert this to a `gebaude_t`. The left-hand side assigns a constant pointer to this gebaude_t building.

The check will presumably pass if it's a building and fail otherwise.

```c++
					t = gb->get_tile()->get_desc()->get_type();
```
Having this building, we get its tile, and then the description of the building, and then the "type" of building from `get_type()`. This is not a programmatic type, but something else. The declaration unhelpfully notes "see gebaeude_t and hausbauer for the different types".
* All we know it returns a `building_desc_t::btype`. 
* `btype` is an enum declared at `descriptor/building_desc.h:L121` and only has buildings. city_res = 37, city_com = 38, and city_ind = 39 look promising.
* `gebaeude.h:L155` overloads the constructor of `type`. 
  * Sometimes the constructor only knows `obj_t::typ`, which covers things from clouds to depots to schedule markers, and this seems wrong here.
  * Sometimes the constructor knows also the player, co-ords, and a pointer to the `building_tile_desc_t`.
  * TBH I think the comment is a red herring and ``building_tile_desc_t::btype`` is what we're dealing with.

So `t` is the `btype` which is residential/commercial/industrial.
```c++
				}
			}

			int i = -1;
			switch(t) {
				case building_desc_t::city_res: i = 0; break;
				case building_desc_t::city_com: i = 1; break;
				case building_desc_t::city_ind: i = 2; break;
				default: ;
			}
```
And that's confirmed here. This switch assigns a score to `i` depending on the type of the building on the candidate tile.
```c++
			if (i >= 0) {
				ind_score += ind_neighbour_score[i];
				com_score += com_neighbour_score[i];
				res_score += res_neighbour_score[i];
```
This is complicated!
The RCI_neighbour_score variables must be arrays. The default values are in simcity.cc at ~L364 as follows:
```c++
static sint16 ind_neighbour_score[] = { -8, 0,  8 };
static sint16 com_neighbour_score[] = {  1, 8,  1 };
static sint16 res_neighbour_score[] = {  8, 0, -8 };
```

But they can be altered in simuconf.tab as "ind_near_res" (for the top-left cell in the matrix above), etc., and might be saved in savegames. Neither the official Extended config nor pak128.Britain-Ex change them, so we can expect the default value to be used.

If the candidate tile is not an RCI citybuilding, then the if-checks fails, and all the RCI_score values are unchanged.

If the candidate tile is residential, we pass the check, and take the leftmost 'column' of the matrix, so `ind_score` 'increases' by -8, `com_score` increases by 1, and `res_score` increases by 8.

If the candidate tile is commercial, we pass the check, and take the middle 'column' of the matrix, so `ind_score` is unchanged, `com_score` increases by 8, and `res_score` increases by 1.

If the candidate tile is industrial, we pass the check, and take the rightmost 'column' of the matrix, so `ind_score` increases by 8, `com_score` is unchanged, and `res_score` 'increases' by -8.

```c++
			}
		}
	}
```
At this point, we have had a look around the neighbourhood and decided whether it's mostly R, C or I and the appropriate score will be highest. E.g. at default values if all 25 tiles were residential, we'd have `ind_score` -200, `com_score` 15 (because of the starting score), and `res_score` 200. So the limit of these numbers is ±200. If 25 tiles were commercial, we'd have `ind_score` 0, `com_score` 190, and `res_score` 25.

However, debug logging shows that RES scores in my observation game, running on the relocate-dev branch, are consistently around 1300. The highest score is 1417, and the lowest is 1275, even when the 5x5 is blank tiles without any citybuildings. A suspiciously large number are at exactly multiples of 25 (e.g. 1275, 1300). This might be due to changes in my code or because there's `res_start_score` is being set somewhere and I've missed it. Ah, it's set in cityrules.tab. I wasn't expecting that. 

There's a very interesting [pak128.Britain-Ex commit](https://github.com/jamespetts/simutrans-pak128.britain/commit/eeb5184cd924c32caf369a4747fa448866e5cdb7) explaining that the balance is based on 10-40 industries per city! The settings in that pakset [are currently](https://github.com/jamespetts/simutrans-pak128.britain/blob/e36ec2321681baa06654be06e4b169965c0beec9/config/cityrules.tab#L74C1-L78C67):

```
#
# relative affinities for certain building types which can lead to clustering of certain building types
#

# Note that the below scores are stored as signed 16 bit integers.
# avoid building next to industry
res_start_score = 1250
res_near_ind = -8
res_near_com = 0
res_near_res = 25

# everywhere is good, next to com best
com_start_score = -125
com_near_ind = 1
com_near_com = 6
com_near_res = 0

# next to res means expensive filters and no truck after 10 pm => avoid this ...
ind_start_score = -95
ind_near_ind = 8
ind_near_com = 0
ind_near_res = -12
```

So in this pakset if all 25 tiles were residential (which is of course impossible), we'd have `ind_score` -395, `com_score` -125 (entirely due to the starting score), and `res_score` 1875. If all 25 tiles were commercial, we'd have `ind_score` -95, `com_score` 25 (barely positive), and `res_score` 1250. This helps to explain why pak128.Britain-Ex always has a large map-wide surplus of workers and why in the testing of the relocation branch I only see residential buildings being built. 


```c++
}
```
When we return to the calling function, the variables whose references it passed in will be updated accordingly.

-----

# stadt_t::build_city_building()

We are interested in the parts just before, and after, `bewerte_res_com_ind()` has returned.

```c++
	int employment_wanted  = get_unemployed() / 4;
	int housing_wanted = get_homeless();
```
These values are freshly generated from the bev/won/arb system. According to `gui_city_stats_t::update_table():L215ff.`, the debug UI shows the values returned by those two functions. In my test game's city of Redington, the UI showed about -1500 (checked: -1633) from `get_homeless()` and about 700 (checked: 727) from `get_unemployed()`, so `employment_wanted` will be about 175. 

## RCI sums

```c++
	const int sum_industrial   = industrial_suitability  + ( relocation ? relocated_adjusted_jobs : employment_wanted );
	const int sum_commercial = commercial_suitability  + ( relocation ? relocated_adjusted_jobs : employment_wanted );
	const int sum_residential   = residential_suitability + ( relocation ? relocated_adjusted_population : housing_wanted);
```
* The existing code marries the results from `bewerte...` and bev/won/arb. 
* In the code before my patch:
  * (Ignore this, I was using default values before I discovered `start_score`s were set in `cityrules.tab`)
  * ~~Values for an empty neighbourhood would be R (0 + -1500) = -1500, C (0 + 175) = 175, I (0 + 175) = 175.~~
  * ~~Results from a typical neighbourhood with 3 rows of residential tiles and 2 rows of road tiles would be R (120 + -1500) = -1380, C (15 + 175) = 190, I (-120 + 175) = 55.~~
  
  * Here are desirability sums from various cities in the test map:
    * R 105, C 179, I 258 (this was on the fourth city growth attempt)
    * R 32, C 202, I 253 (second attempt)
    * R 107, C 214, I 205
    * R 157, C 170, I 221
* In the code after my patch, when I tested pruning Redington by removing an industrial building, `relocated_adjusted_population` started at 0 and spiralled rapidly downwards to -372 as housebuilding boomed, while `relocated_adjusted_jobs` was doggedly stuck at 6. So
  * Values for an empty neighbourhood should have started at R (0 + 0) = 0, C (0 + 6) = 6, I (0 + 6) = 6. 
  * Results from a typical neighbourhood with 3 rows of residential tiles and 2 rows of road tiles should be R (120 + 0) = 120, C (15 + 6) = 22, I (-120 + 6) = -114.
* But the results from my logging of Redington are typically as follows:
  * In Redington, at (241,85), the desirability sums are R 1300, C -119, I -113
  * In Redington, at (239,82), the desirability sums are R 1187, C -119, I -101
  * In Redington, at (229,83), the desirability sums are R 926, C -119, I -89
*



## "Temporary" global jobs/pops system

```c++
	// This is a temporary system intended to prevent an imbalance between jobs and population
	// arising until the completely new town growth algorithm is implemented.
	const sint64 world_jobs = welt->get_finance_history_month(0, karte_t::WORLD_JOBS);
```

As explained below in the discussion of `citylist_frame_t::update_label()`, the value on the test map is 33,294. 

```c++
	const sint64 monthly_job_demand_global = welt->calc_monthly_job_demand();
	if ((world_jobs * 100l) > (monthly_job_demand_global * 110l))
	{
		worker_shortage = true;
	}
	else if ((monthly_job_demand_global  * 100l) > (world_jobs * 110l))
	{
		job_shortage = true;
	}
```
I lost the calculations along with my Internet connection, but the outcome, confirmed by debug logging, is that on the test map `worker_shortage` is TRUE and `job_shortage` is FALSE, and by significant margins.

We can skip some code about piers which is irrelevant to our purpose and resume with this:

```c++
if (!worker_shortage && (sum_commercial > sum_industrial  &&  sum_commercial > sum_residential)) {
```
This path is taken if there's NOT a worker shortage AND `sum_commercial` is higher than both other sums. On the test map, in Nether Cigenton, at (110,188), the sums were right but that was trumped by a worker shortage. 

```c++
		h = hausbauer_t::get_commercial(0, size_single, current_month, cl, region, new_town, neighbor_building_clusters,pier_sub_1_mask,pier_sub_2_mask);
```
This code sets `h` as a commercial building  (that is, a particular type of COM citybuilding from this pakset, not a `gebaude_t` building object yet), as long as there's a valid one in the pakset, but we've not committed to building it yet.. 

(The first parameter here, here set at 0, is `level`. Looking at `hausbauer_t::get_city_building_from_list()::L1180ff.`, it seems that the `level` parameter here is a minimum level, so the function will start looking at 0 and then increase the level over loops until it finds one that matches, given the other requirements. I haven't checked, but it raises the possibility that the `size` parameter [set here at `size_single` might work the same way.)
(BTW the underlying function `hausbauer_t::get_city_building_from_list()` has an `allow_earlier` parameter, which in this line is set by this function's `new_town` parameter. This would be one trail to follow to understand why Extended no longer has historical buildings on new maps, though it's also possible that they're all getting renovated away. Another possibility is in `hausbauer_t::build()::L739`; the current code `gb->add_alter(10000ll);` (where `alter` is German for "older") is related to this, this line seems essentially identical to Standard but might have been moved to a different part of the function).
```c+++
		if (h != NULL) {
			want_to_have = building_desc_t::city_com;
		}
	}
```
If we could a suitable commercial building in the pakset, we set `want_to_have` accordingly.

```c++
	if (!worker_shortage && (h == NULL  &&  sum_industrial > sum_residential  &&  sum_industrial > sum_commercial)) {
```
This path is taken if there's NOT a worker shortage, we have NOT picked a commercial building already, AND `sum_industrial` is higher than both other sums. On the test map, in Monk Daringnor, at (243,183), the sums were right but that was trumped by a worker shortage.

```c++
		h = hausbauer_t::get_industrial(0, size_single, current_month, cl, region, new_town, neighbor_building_clusters,pier_sub_1_mask,pier_sub_2_mask);
		if (h != NULL) {
			want_to_have = building_desc_t::city_ind;
		}
	}
```
So again `h` is provisionally set as an industrial citybuilding if there's one in the pakset, paired with `want_to_have` being set (or re-set) to industrial.

```c++
	if (h == NULL  &&  ((sum_residential > sum_industrial  &&  sum_residential > sum_commercial) || worker_shortage)) {
```

This path is taken if we have NOT picked a commercial or industrial building already, AND ( EITHER `sum_industrial` is higher than both other sums OR there's a `worker_shortage`). This path was taken in every recent example on the test map, because the worker shortage prevented either path above being taken.

```c++
		if (!job_shortage || worker_shortage)
		{
			h = hausbauer_t::get_residential(0, size_single, current_month, cl, region, new_town, neighbor_building_clusters,pier_sub_1_mask,pier_sub_2_mask);
		}
		if (h != NULL) {
			want_to_have = building_desc_t::city_res;
		}
	}

```
And now we a sub-path that's only taken if there's there is a worker shortage or there is NOT a job shortage. There's rather odd coding as I don't see how we can have a job and worker shortage at the same time. If we take this sub=path, then we set `h` as a residential building and (re)set `want_to_have` as a residential building, overriding any previous picks. This path was taken in every recent example on the test map, because of the worker shortage.

```c++
	if (h == NULL) {
		// Found no suitable building.  Return!
		return;
	}
```

Pretty obvious handling of the failure case.

## "Temporary" jobs/pops system flowchart 
This flowchart attempts to summarize the code above. I'm not sure I've covered every possible permutation of the residential paths, but I've already spent a couple of hours on this so let's move on.

<img max-width="1158" max-height="4017" alt="Jobs-pops flowchart 260228a" src="https://github.com/user-attachments/assets/98a35a3e-959c-4387-b0e0-a3cd32f2e483" />

## Housekeeping and updating won/arb

```c++
	if (h != NULL) {
```

If a target building type has been identified, then the function now does some housekeeping to check that the target tile has an access road and foundations, sorting those out if needed, and choosing the best orientation (in terms of cardinal directions).

The next few lines are easy to overlook, but this is where the new building is actually built.

```c++
		gebaeude_t* gb = hausbauer_t::build(NULL, pos, layout, h);
```

See below for a full analysis of this function.

```
		add_gebaeude_to_stadt(gb, false, map_generation, map_generation);
		reset_city_borders();
```

## `want_to_have`

As the flowchart shows, `want_to_have` (WTH) defaults to ??` building_desc_t::unknown`, and is only set if suitable building of the right  (R/C/I) type was found in the pakset. 


```c++
		switch(want_to_have) {
			case building_desc_t::city_res:   won += h->get_level() * 10; break;
```
If `want_to_have` is `res`, then we increase `won` (the population "with a residence (wohnung)", as per `simcity.h::stadt_t::L196) by 10 times the level of the new residential building.

```c++
			case building_desc_t::city_com:   arb +=  h->get_level() * 20; break;
			case building_desc_t::city_ind: arb +=  h->get_level() * 20; break;
			default: break;
		}
```
If `want_to_have` is `com` or `ind`, then we increase `arb (the population "with a job (arbeit)", as per `simcity.h::stadt_t::L195) by 20 times the level of the new commercial or industrial building. If `want_to_have` is still `unknown`, we exit the switch.

```c++

```

---
# citylist_frame_t::citylist_frame_t()

```c++
#ifdef DEBUG
	add_table(4,1);
	{

		new_component<gui_label_t>("(DBG)wolrd's worker needs factor:");
		add_component(&lb_worker_shortage);
		new_component<gui_label_t>("(DBG)job_shortage:");
		add_component(&lb_job_shortage);
	}
	end_table();
#endif
```

# citylist_frame_t::update_label()

```c++
{
	citizens.buf().append(translator::translate("Total inhabitants:"));
	citizens.buf().append(world()->get_finance_history_month()[0], 0);
	citizens.update();

	fluctuation_world.set_value(world()->get_finance_history_month(1, karte_t::WORLD_GROWTH));
	resize(scr_size(0, 0));

#ifdef DEBUG
	const sint64 world_jobs = world()->get_finance_history_month(0, karte_t::WORLD_JOBS);
```
`WORLD_JOBS` is the total jobs, calculated from cities' `HIST_JOBS`. Annoyingly it isn't displayed anywhere in the UI, but the test map is small enough that we can manually calculate it as 33,294.
```c++
	const sint64 monthly_job_demand_global = world()->calc_monthly_job_demand();
```
See the analysis below. This is based on world pop, commuting chance and an adjustment factor. On the test map it's 153.
```c++
	// If this is negative, the new city will not be able to build a single house to begin with,
	// so citybuilding will not build anything and the process will be aborted.
	const sint64 res_needs_factor = (world_jobs * 100l) - (monthly_job_demand_global * 110l);
```
So on the test map, `res_needs_factor` = (33,294 * 100 = 3,329,400) - (15267 * 110 = 1,679,370) = 1,650,030. That's safely positive. And the UI confirms my calculations. This is the same as the calculations carried out in the "temporary" global jobs/pops system.

```c++
	lb_worker_shortage.buf().append(res_needs_factor,0);
	lb_worker_shortage.set_color(res_needs_factor<0? COL_DANGER:SYSCOL_TEXT);
	lb_worker_shortage.set_tooltip("This should not be a negative!");
	lb_worker_shortage.update();
```
Confirmation that this is what's displayed in the City List label.
```c++
	const sint64 job_needs_factor = (monthly_job_demand_global * 100l) - (world_jobs * 110l);
```
This is roughly but not quite the reverse of the above.

So on our test map, `job_needs_factor` = (15267 * 100 = 1,526,700) - (33,294 * 110 = 3,662,340) = -2,135,640. Just as the previous number was safely positive, this one is safely negative. And the UI confirms it. 
```c++
	lb_job_shortage.buf().append(job_needs_factor,0);
	lb_job_shortage.update();

#endif

}
```
And confirmation that this is what the label shows.

## sint64 karte_t::calc_monthly_job_demand() const
```c++
{
	sint64 value = (get_finance_history_month(0, karte_t::WORLD_CITIZENS) * get_settings().get_commuting_trip_chance_percent()) / get_settings().get_passenger_trips_per_month_hundredths();
	return value;
}
```
So this is ( total world pop * commuting percentage ) / passenger_trips_per_month_hundredths

So this is  (test map's 119,086 * pakset's 20 ) = 2381720 / pakset's 156 = 15267.4358974, confirmed by debug logging as 15267.

---

# hausbauer_t::build()

Comment at declaration:

```
Main function to build all non-traffic buildings, including factories.
	 * Building size can be larger than 1x1.
	 * Also the underlying ground will be changed to foundation.
	 * @param param if building a factory, pointer to the factory,
	 *              if building a stop, pointer to the halt handle.
	 *
	 * @return The first built part of the building. Usually at @p pos, if this
	 *         building tile is not empty.
```

The parameters passed from `stadt_t::build_city_building()` in the 'housekeeping' code are `(NULL, pos, layout, h)`. The internal versions are `(player_t* player, koord3d pos, int org_layout, const building_desc_t* desc, void* param)`. My understanding is that "layout" here is about the compass orientation of the building. 

Actually, having scanned the whole function, there's nothing here that's really relevant to city growth. It just does the dirty shovel-work of clearing the tile(s), adjusting the landscape and putting the building on the map.

---

# Draft flowchart of RCI decision

For use on https://www.flowchart.fun/

Is there a worker shortage?
  NO: Is sum_commercial higher than the other sums?
    YES: Is there a suitable commercial building in the pakset?
      YES: h = Level 0 commercial building want_to_have = city_com .color_green
        PROVISIONAL PICK: (Is sum_industrial higher than the other sums?)
      NO: (Is sum_industrial higher than the other sums?)
  NO: Is sum_industrial higher than the other sums?
    YES: Is there a suitable industrial building in the pakset?
      YES: h = Level 0 industrial building  want_to_have = city_ind .color_green
        PROVISIONAL PICK: (Is sum_residential higher than the other sums?)
      NO: (Is sum_residential higher than the other sums?)
  YES: Is sum_residential higher than the other sums?
    YES: Is there still a worker shortage?
      YES: (Is there a suitable residential building in the pakset?)
      NO: (Is there a job shortage?)
    YES: Is there a job shortage?
      NO: Is there a suitable residential building in the pakset?
        YES: h = Level 0 residential building want_to_have = city_res .color_green
          FINISHED: Continue with build_city_building() .color_black
        NO: (Searched failed, function returns)
      YES: Have we picked \(h\) a building yet?
        NO: (want_to_have = city_res)
          FAILED: (Searched failed, function returns)
    NO: Searched failed, function returns .color_red