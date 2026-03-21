# Explorations

In my `hp-sauce-2603-dev` branch, `obj_t::~obj_t(): couldn't remove...` is at `/obj/simobj.cc:L93`.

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

# Error messages

```c++
Warning: obj_t::~obj_t():	couldn't remove 0x7abf7c2d0150 from 2106,1967,15
ERROR: vehicle_base_t::leave_tile():	'typ 65' 0x7abf98199030 could not be removed from 2106 1967
For help with this error or to file a bug report please see the Simutrans forum:
https://forum.simutrans.com
```
Repeated thousands of times. This is the access tile for the 48,000 employee car factory.


