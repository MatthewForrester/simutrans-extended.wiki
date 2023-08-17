### Display convoy owner, etc.

I want to display the owner, and potentially other details, of the convoy that caused the desync.

`convoi.h` has a suitable public function: `player_t * get_owner() const { return owner; }`.

So it could be called as something like `possible_desync_convoi_object.get_owner()`.

The problem is that I currently have `possible_desync_convoy`, which is an `uint32`.

Somehow I need to convert this into a pointer to `possible_desync_convoi_object`.

I guess one step is to look at what stores and accesses the convoi ID. `convoi_t::char name_and_id` stores the player-editable convoy name and ID (in brackets), but using that is going to involve parsing a char array and other messiness.