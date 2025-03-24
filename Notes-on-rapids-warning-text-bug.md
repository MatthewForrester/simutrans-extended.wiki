Conveniently, some relevant code seems to be right at the top of /gui/way_info.cc:

Starting [at line 33 of the latest commit](https://github.com/MatthewForrester/simutrans-extended/blob/a69bf4c0646ef4b81b9d1f74206ed3a14a669c0c/gui/way_info.cc#L33):

```cpp
static char const* const speed_resticted_text = "speed_restricted";
```
This first line should help us to confirm that we the right English localization. But [looking at en.tab shows](https://github.com/MatthewForrester/simutrans-extended/blob/a69bf4c0646ef4b81b9d1f74206ed3a14a669c0c/simutrans/text/en.tab#L6165C1-L6167C1) that "speed_restricted" should give us this error message:
```
speed_restricted
The speed of this way is restricted for reasons other than the nature of the way itself, e.g. by being in a built-up area.
```

That isn't the message we are seeing here. We are seeing "The speed is limited on account of being in a built-up area". That's [a different message](https://github.com/MatthewForrester/simutrans-extended/blob/a69bf4c0646ef4b81b9d1f74206ed3a14a669c0c/simutrans/text/en.tab#L5293), `(speed_restricted_by_city)`.

```cpp
const uint8 severity_color[6] =
{
	COL_GREEN, COL_LIGHT_YELLOW, 30, COL_ORANGE, COL_RED, COL_PURPLE-1
};

gui_way_detail_info_t::gui_way_detail_info_t(weg_t *way)
{
	this->way = way;

	speed_restricted.set_image(skinverwaltung_t::alerts ? skinverwaltung_t::alerts->get_image_id(2) : IMG_EMPTY, true);
	speed_restricted.set_tooltip( translator::translate(speed_resticted_text) );

	set_table_layout(1,0);
	set_margin(scr_size(D_MARGIN_LEFT, D_V_SPACE), scr_size(D_H_SPACE, 0));
}
```