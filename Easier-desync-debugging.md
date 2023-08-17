### Display convoy owner, etc.

I want to display the owner, and potentially other details, of the convoy that caused the desync.

`convoi.h` has a suitable public function: `player_t * get_owner() const { return owner; }`.

So it could be called as something like `possible_desync_convoi_object.get_owner()`.

The problem is that I currently have `possible_desync_convoy`, which is an `uint32`.

Somehow I need to convert this into a pointer to `possible_desync_convoi_object`.

I guess one step is to look at what stores and accesses the convoi ID. `convoi_t::char name_and_id` (accessed by `convoi_t::get_name()`) stores the player-editable convoy name and ID (in brackets), but using that is going to involve parsing a char array and other messiness. There are also two functions, the read-only `get_internal_name()` and the editable `access_internal_name()` that somehow combine `name_and_id` with `name_offset`. `name_offset` really needs an explanation, but I suspect it is the name without the bracketed ID number.

Looking into the uses of name_offset shows two things. Firstly, `convoi.cc`'s `convoi_t::set_name()` contains code (L759) to "check if there is an id in the name string", so potentially we can pull IDs out of the string and compare it to to a uint32 casted to a char array. But that means doing a loop through every convoy, which seems rather time-consuming. 

Secondly , in `quickstone_tpl.h` L251 there is `quickstone_tpl<T>::get_id() which "may be used as an ID for the referenced object". This is accessible as `convoihandle_t::get_id()`. 

Unfortunately, there is zero documentation. The entire `convoihandle_t.h` file is as follows:

```c++
#ifndef CONVOIHANDLE_T_H
#define CONVOIHANDLE_T_H


#include "tpl/quickstone_tpl.h"

class convoi_t;

typedef quickstone_tpl<convoi_t> convoihandle_t;

#endif
```

There is no `convoihandle_t.cc`.

---

Another route: how does the convoy ID get added to the `debug_sum`? OK, it uses `self.get_id()` too in `convoi.cc` L1373. This returns `entry`, which is a `uint16`. So that's comparable to a uint32.

Looking through `quickstone_tpl.h`, there is an overloaded `operator==` for checking variable `entry`, which looks useful.