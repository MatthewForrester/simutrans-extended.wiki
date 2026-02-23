##  stadt_t::bewerte_res_com_ind()

```c++
// find out, what building matches best
void stadt_t::bewerte_res_com_ind(const koord pos, int &ind_score, int &com_score, int &res_score)
```

This function is called by both `build_city_building()` and `renovate_city_building()`. In the late case, the score parameters are calculated from the city's homeless & unemployed based on the bev/arb/won system.

```c++
{
	koord k;
```
That is the co-ordinates of the tile where we are thinking of building (let's call it the target tile). It's randomly chosen and already checked to avoid town halls etc.
```c++
	ind_score = ind_start_score;
	com_score = com_start_score;
	res_score = res_start_score;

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
Having this building, we get its tile, and then the description of the building, and then the "type" of building. This is not a programmatic type, but something else. The declaration unhelpfully notes "see gebaeude_t and hausbauer for the different types". 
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
```c++
			if (i >= 0) {
				ind_score += ind_neighbour_score[i];
				com_score += com_neighbour_score[i];
				res_score += res_neighbour_score[i];
			}
		}
	}
}
```