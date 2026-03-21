# Explorations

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

# Error messages

```c++
Warning: obj_t::~obj_t():	couldn't remove 0x7abf7c2d0150 from 2106,1967,15
ERROR: vehicle_base_t::leave_tile():	'typ 65' 0x7abf98199030 could not be removed from 2106 1967
For help with this error or to file a bug report please see the Simutrans forum:
https://forum.simutrans.com
```
Repeated thousands of times. This is the access tile for the 48,000 employee car factory.

I am also starting to get division by zero errors for the first time today....


