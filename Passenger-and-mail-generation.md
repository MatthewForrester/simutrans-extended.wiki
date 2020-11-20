The passenger and mail generation code is found in [simworld.cc](https://github.com/jamespetts/simutrans-extended/blob/master/simworld.cc). 

# Calling code

In a normal game it is called by this function:

```c++
void *step_passengers_and_mail_threaded(void* args)
```

That function initializes threads, including ensuring that the random seed for each thread is network-safe. The comments note that

`The generate passengers function is called many times (often well > 100) each step; the mail version is called only once or twice each step, sometimes not at all.`

The actual passenger and mail generation code is called by one of two loops, selected by a complex series of preprocessor branches. If I have followed then the paths correctly, then if the code is *not* in FIXED_PASSENGER_NUMBERS_PER_STEP_FOR_TESTING mode, this loop does the calling:

```cpp
		for (uint32 i = 0; i < 2; i++)
		{
			karte_t::world->generate_passengers_or_mail(goods_manager_t::passengers);
			karte_t::world->generate_passengers_or_mail(goods_manager_t::mail);
		}
```

# karte_t::generate_passengers_or_mail

## Declaration


```cpp
sint32 generate_passengers_or_mail(const goods_desc_t * wtyp);
```
So this function returns a signed 32-bit integer [*why? an error code?*]

It is passed two parameters. Firstly, the  goods class (either **passengers** or **mail**). Then there is some sort of pointer dereference(?) that I don't understand. Then there is **wtyp**. This often means 'way type', but that makes no sense here. So I speculate that it refers to passenger and mail classes, perhaps as a way to use an existing template or other existing code.

## Definition