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

That localization key occurs only one place in this file, [line 627](https://github.com/MatthewForrester/simutrans-extended/blob/a69bf4c0646ef4b81b9d1f74206ed3a14a669c0c/gui/way_info.cc#L627). This appears to be the key passage so let's go through it line by line from 597:


```cpp
		if (restricted_speed != SINT32_MAX_VALUE) {
```
`restricted_speed` is set in line 461 from `way->get_max_speed()` if `(way->get_desc()->get_topspeed() > way->get_max_speed()`, which presumably means if the theoretical top speed of this waytype is higher than the actual max speed applicable to this way.
```cpp
			new_component<gui_empty_t>();
			add_table(2,1);
			{
				add_component(&speed_restricted);
				if( tunnel ) {
					if (way->get_max_speed() == tunnel->get_desc()->get_topspeed() || tunnel->get_desc()->get_topspeed_gradient_1() || tunnel->get_desc()->get_topspeed_gradient_2())
					{
						new_component<gui_label_t>("(speed_restricted_by_tunnel)", SYSCOL_TEXT_STRONG);
					}
				}
				else if (bridge) {
					if (way->get_max_speed() == bridge->get_desc()->get_topspeed() || bridge->get_desc()->get_topspeed_gradient_1() || bridge->get_desc()->get_topspeed_gradient_2())
					{
						new_component<gui_label_t>("(speed_restricted_by_bridge)", SYSCOL_TEXT_STRONG);
					}
				}
				else if (wayobj) {
					if (way->get_max_speed() == wayobj->get_desc()->get_topspeed() || wayobj->get_desc()->get_topspeed_gradient_1() || wayobj->get_desc()->get_topspeed_gradient_2())
					{
						new_component<gui_label_t>("(speed_restricted_by_wayobj)", SYSCOL_TEXT_STRONG);
					}
				}
				else if (way->is_degraded()) {
					new_component<gui_label_t>("(speed_restricted_by_degradation)", SYSCOL_TEXT_STRONG);
				}
				else if (way->is_crossing()) {
					new_component<gui_label_t>("(speed_restricted_by_crossing)", SYSCOL_TEXT);
				}
				else {
					new_component<gui_label_t>("(speed_restricted_by_city)", SYSCOL_TEXT_STRONG);
				}
			}
		}
```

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