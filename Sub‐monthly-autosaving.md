### 1. Find sub-monthly seasonal (snowline) change counter

* Seems to be `simworld.cc:L325 karte_t::recalc_season_snowline(bool set_pending)`
* The key interpolation algorithm is line 333
* It's called in `simworld.cc:init():L1429` with `false` parameter
* And `simworld.cc:step():L5438` with `true` ←←← this is the model to follow
* And `simworld.cc:load():L9235` with `false`

### 2. Find autosaving setting
* `dataobj/environment.h:L485` is `static sint32 autosave`
* It's clamped between 0 and INT_MAX in `dataobj\settings.cc\parse_simuconf():L2387`
* It's called in `simworld.cc:new_month():L4709` if not in networkmode or showing new world dialogue.

### 3. Find saving function
* From the previous step, we learned that `save()` is called in  `simworld.cc:new_month():L4712`.
* Basically let's follow the model of the existing autosave call as closely as possible.
* But keep monthly and submonthly autosaves separate using separate names, as the latter are highly likely to be buggy.

### 4. Find all the things that are tidied up before auto?/manually? saving
* Actually, we can save manually at any time (though presumably *between* ticks, not in them???).
* So whatever tidying up is done for manual saves could also be replicated for this.
* Start by looking at everything that calls `save()`

### 5. Add new (negative?) values to autosaving setting and store them
* Need to learn how to save settings in `settings.xml`, savegames, etc.

### 6. Trigger the save function using the new values at the sub-monthly change counter
* We really, really want to do this at the start or end of the tick to minimize the chance of variables being in a temporary state.
* Need to reset the sub-monthly counter in `new_month()` unless we are piggy-backing on the seasonal counter.