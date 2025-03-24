Conveniently, some relevant code seems to be right at the top of /gui/way_info.cc:

Starting [at line 33 of the latest commit](https://github.com/MatthewForrester/simutrans-extended/blob/a69bf4c0646ef4b81b9d1f74206ed3a14a669c0c/gui/way_info.cc#L33):

```cpp
static char const* const speed_resticted_text = "speed_restricted";
```
This first line should help us to confirm that we are looking at the right English localization. But [looking at en.tab shows](https://github.com/MatthewForrester/simutrans-extended/blob/a69bf4c0646ef4b81b9d1f74206ed3a14a669c0c/simutrans/text/en.tab#L6165C1-L6167C1) that "speed_restricted" should give us this error message:
```
speed_restricted
The speed of this way is restricted for reasons other than the nature of the way itself, e.g. by being in a built-up area.
```

That isn't the message we are seeing here. We are seeing "The speed is limited on account of being in a built-up area". That's [a different message](https://github.com/MatthewForrester/simutrans-extended/blob/a69bf4c0646ef4b81b9d1f74206ed3a14a669c0c/simutrans/text/en.tab#L5293), `(speed_restricted_by_city)`.

That localization key occurs only one place in this file, [line 627](https://github.com/MatthewForrester/simutrans-extended/blob/a69bf4c0646ef4b81b9d1f74206ed3a14a669c0c/gui/way_info.cc#L627). This appears to be the key passage so let's go through it line by line from 597:


```cpp
		if (restricted_speed != SINT32_MAX_VALUE) {
```
`restricted_speed` initalizes to `SINT32_MAX_VALUE` but is set in line 461 from `way->get_max_speed()` if `(way->get_desc()->get_topspeed() > way->get_max_speed()`, which presumably means if the theoretical top speed of this way (or waytype?) is higher than the actual max speed applicable to this way. So this code is only called if there's a speed restriction.
```cpp
			new_component<gui_empty_t>();
			add_table(2,1);
			{
				add_component(&speed_restricted);
```
This displays a GUI component. Confusingly, this `speed_restricted` is different from the one in line 33: it's not the text literal or the string that's in, but a `gui_image_t` so almost certainly the triangular warning icon.
```cpp
				if( tunnel ) {
```
`tunnel` isn't a Boolean, but `const tunnel_t *tunnel`, which looks like a pointer to a tunnel object. If one exists then...
```cpp
					if (way->get_max_speed() == tunnel->get_desc()->get_topspeed() || tunnel->get_desc()->get_topspeed_gradient_1() || tunnel->get_desc()->get_topspeed_gradient_2())
					{
						new_component<gui_label_t>("(speed_restricted_by_tunnel)", SYSCOL_TEXT_STRONG);
					}
				}
```
...we check whether the tunnel max speed is actually the limiting factor, and if it is, we display the appropriate error message.
```cpp
				else if (bridge) {
					if (way->get_max_speed() == bridge->get_desc()->get_topspeed() || bridge->get_desc()->get_topspeed_gradient_1() || bridge->get_desc()->get_topspeed_gradient_2())
					{
						new_component<gui_label_t>("(speed_restricted_by_bridge)", SYSCOL_TEXT_STRONG);
					}
				}
```
This does the same thing again: if there's a pointer to a bridge object, and that's actually the limiting factor, display the appropriate error message.
```cpp
				else if (wayobj) {
					if (way->get_max_speed() == wayobj->get_desc()->get_topspeed() || wayobj->get_desc()->get_topspeed_gradient_1() || wayobj->get_desc()->get_topspeed_gradient_2())
					{
						new_component<gui_label_t>("(speed_restricted_by_wayobj)", SYSCOL_TEXT_STRONG);
					}
				}
```
Same again, but this time a pointer to a `wayobj` instead.
```cpp
				else if (way->is_degraded()) {
					new_component<gui_label_t>("(speed_restricted_by_degradation)", SYSCOL_TEXT_STRONG);
				}
```
Slightly different: this uses a getter to checker whether the way has the degraded flag, and displays an appropriate error message if so.
```cpp
				else if (way->is_crossing()) {
					new_component<gui_label_t>("(speed_restricted_by_crossing)", SYSCOL_TEXT);
				}
```
Same again but for the crossing flag. So far, the tile in the bug report has not met any of these cases.
```cpp
				else {
					new_component<gui_label_t>("(speed_restricted_by_city)", SYSCOL_TEXT_STRONG);
				}
			}
		}
```
So it falls through to the last remaining code-path, the *de facto* default: `(speed_restricted_by_city)`.

So the bug is that the Info Window code does not check whether the speed restriction is caused by 'rapids', and falls through to an inappropriate error message.

That suggests to me that there are three, complementary, aspects to fully resolving this bug:
1. Change the current *de facto* default path so that it properly checks whether the speed restriction is actually caused by being in a city, just like the other code-paths above it do.
2. Add another code-path below that which checks whether the speed restriction is caused by rapids (how?§) and displays an appropriate message if so.
3. Add a proper fall-through default at the end, using the `speed_restricted` text, and perhaps make that message more generic, removing the reference to built-up areas.

Of course, suggesting things to add to the Simutrans codebase is much easier than actually doing it! :weary: 

### (2) Code-path for rapids

We need a way to check whether this way is a Small River (and possibly other way, depending on paket??) and whether it's a slope.

####Dead end: Canal height limits commit

The only commit message referring to rapids is `8b85fb4c448d03e2dabc34b909a10b37d9b658ff CHANGE: Disapply canal height limit for slope tiles to allow canalising rapids`, which a height check to `wegbauer.cc` L609. The old code was
```cpp
	if(max_altitude > 0 && altitude > max_altitude)
	{
		// Too high
		return false;
	}
```
and the new code is
```cpp
	if(max_altitude > 0 && altitude > max_altitude && (from->get_grund_hang() + to->get_grund_hang() == 0))
	{
		// Too high - exclude slope tiles from this to allow canalising rapids
		return false;
	}
```
so the rapids check is 
```cpp
 && (from->get_grund_hang() + to->get_grund_hang() == 0)
```

Unfortunately, this isn't really much help for the purposes of a GUI window, because we don't have the kind of `from`...`to` data that would be possessed by a function building a way.

####Slope type
The Standard documentation shows a class `slope_t` is declared in `dataobj./ribi.h` L20. That suggests that we might be able to use the same strategy as for the code-paths for bridges & tunnels: is there a pointer to an object of this class? (L108 also has an older version of that, `slope4_t`, so we might need to account for older savegames that use that as well.) It turns out that the `bridge` and `tunnel` pointers are initialized in L59-60 like this:
```cpp
		const bruecke_t *bridge = gr->find<bruecke_t>();
		const tunnel_t  *tunnel = gr->find<tunnel_t>();
```
`gr` here is obviously going to be "Grund", something giving the tile and L52 confirms it: it's a koord3d. That seems like a model we might be able to follow. Those two functions are in the *grund_t namespace.