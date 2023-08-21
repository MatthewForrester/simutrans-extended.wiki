## message_t:add_message()

This is used to "Add a message to the message list". Declared as a public member function [in simmesh.h]:

```c++
        void add_message( const char *text, koord pos, uint16 what, FLAGGED_PIXVAL color=SYSCOL_TEXT, image_id image=IMG_EMPTY );
```

Each of the parameters requires careful consideration.

### const char *text
This is a pointer to read-only text (in an array of?) chars.

### koord pos
This is the "position of the event" on the map, in 2D co-ordinates. Although VSCode directed me elsewhere, the `#include`s in simmesg.h make me think that this is declared [in dataobj/koord.h](https://github.com/jamespetts/simutrans-extended/blob/210bfad57f3dbb8ac3c6cbd88787efaf039dc5b4/dataobj/koord.h#L20). I was somehow thinking of koords as being a simpler implementation of a type, but here I learn that we are dealing with a `class koord` with public member variabels `sint16 x` and `y`. So this is going to **copy** the passed instance into a new instance used by this function ([confirmed by Stack Overflow](https://stackoverflow.com/questions/1896369/how-to-use-a-class-object-in-c-as-a-function-parameter)).

### uint what_flags
The declaration has `what`, which appears to be a typo for `what_flags` used in `simmesg.cc`. The names of parameters in declarations have no actual effect and are merely a hint to people reading the code. This indicates the "type of message". It's a uint16.

#### message_t::node::msg_type

The key to this appears to be in `message_t::node::msg_type`, an enum , which [is declared](https://github.com/jamespetts/simutrans-extended/blob/210bfad57f3dbb8ac3c6cbd88787efaf039dc5b4/simmesg.h#L42) as follows:

```c++
	enum msg_typ {
		general      = 0,
		ai           = 1,
		city         = 2,
		problems     = 3,
		industry     = 4,
		chat         = 5,
		new_vehicle  = 6,
		full         = 7,
		warnings     = 8,
		traffic_jams = 9,
		scenario     = 10,
		MAX_MESSAGE_TYPE,
		MESSAGE_TYPE_MASK = 0xf,

		expire_after_one_month_flag = 1 << 13,
		do_not_rdwr_flag            = 1 << 14,
		playermsg_flag              = 1 << 15
	};
```

So it looks like we have a bitfield in the three most significant bits used here and an enum of the kind I'm used to in the four least significant bits (though not all are used). At this point, I am somewhat puzzled as so how the two relate though. For example, the second least significant bit would be set only for 2 (city), 4 (industry), 5 (chat) and 10 (scenario); it's not obvious to me what the common factor is there.

And I can't be absolutely sure of this: it's possible that "type of message" is explained by "msg_typ", but I can't be certain, since message_t also includes [another set of](https://github.com/jamespetts/simutrans-extended/blob/210bfad57f3dbb8ac3c6cbd88787efaf039dc5b4/simmesg.h#L74) "bitfields that contains the messages" containing `ticker_flags` and others, so I will have to look in the definition to be sure.

#### what_bit

And indeed, this is the second thing [in the definition]((https://github.com/jamespetts/simutrans-extended/blob/210bfad57f3dbb8ac3c6cbd88787efaf039dc5b4/simmesg.cc#L119) (after a brief debug message):

```c++
	sint32 what_bit = 1<<(what_flags & MESSAGE_TYPE_MASK);
```

The signed (?) 32-bit local variable `what_bit` is set by bitwise arithmetic. The part in brackets is a standard bit mask check and since it refers back to `MESSAGE_TYPE_MASK` we can now be sure that `what_flags`/`what` is intended to be filled with the items from the enum. `MESSAGE_TYPE_MASK` is 0b1111, which has the particular property of preserving only the four least significant digits. Right now I am most interested in `industry`, which is 4 or 0b0110. 1<<0b0110 gets us 0b1100 as `what_bit`.

#### ignore_flags

```c++
	sint32 what_bit = 1<<(what_flags & MESSAGE_TYPE_MASK);
	if(  what_bit&ignore_flags  ) {
		// wants us to ignore this completely
		return;
	}
```

The function continues on the next line, but really this is the start of a subsection. We then apply another bitmask, `ignore_flags`, which is declared [back in the header file](https://github.com/jamespetts/simutrans-extended/blob/210bfad57f3dbb8ac3c6cbd88787efaf039dc5b4/simmesg.h#L78) as a sint32(!) with the comment "bitfields that contains the messages". "Contains" here can't have its normal English meaning, so it could be a special C++ meaning or it could be a mistranslation from German. It is initialized [in the constructor](https://github.com/jamespetts/simutrans-extended/blob/210bfad57f3dbb8ac3c6cbd88787efaf039dc5b4/simmesg.cc#L66) as 0. If we calculate `0b1100 & 0b0000` then we get `0b0000`, so the `if` test produces `false` and the function proceeds. But presumably [there is a case](#Appendix-3-ignore_flags) where the test produces `true` and the ambiguous comment "wants us to ignore this completely" doesn't really explain what this is.

#### Traffic jam messages

The next chunk of code continues to use `what_bit`.


### FLAGGED PIXVAL color=SYSCOL_TEXT
This is the "message color". [Simcolor.h](https://github.com/jamespetts/simutrans-extended/blob/210bfad57f3dbb8ac3c6cbd88787efaf039dc5b4/simcolor.h#L24) declares this as [a typedef](#Appendix-1-Typedefs) of an uint with the comment "PIXVAL with above flags (eg. transparent) (uint32).[#Appendix-1-Typedefs] The aforementioned flags relate to transparency, player colours, and outlines, so perhaps this is where the magic happens that converts a particular colour in a .png into a player colour.

### image_id image=IMG_EMPTY
This parameter is for the "image associated with message (will be ignored if pos!=koord::invalid)". I presume it's used for icons that appear in message windows, but we shall see. It's another `typedef`  [in display/simimg.h](https://github.com/jamespetts/simutrans-extended/blob/210bfad57f3dbb8ac3c6cbd88787efaf039dc5b4/display/simimg.h#L17), on this occasion a `uint32`.

## welt->get_message()

### Appendix 1 Typedefs

A `typedef` declares an alias for type. Note that compilers see through this and won't prevent you doing the following:
```c++
typedef uint32 horse_height; # hands
typedef uint32 cat_height; # cm
horse_height my_pet_height;
cat_height my_sisters_pet_height;
if(my_pet_height == my_sisters_pet_height) {...
```
Comparing hand and centimetre types is probably not what the coder intended, but all the compiler sees is `uint32`s so won't warn you.

### Appendix 2 Bitfields and endianness

I suddenly wondered whether bitfields are affected by endianness. I had been presuming that the least significant bits are the rightmost ones. [According to Stack Overflow](https://stackoverflow.com/questions/25530342/does-the-result-of-bitwise-operations-depend-on-endianess-in-java-what-about-in?rq=3), I can safely assume this in C++ and it seems that most discussions of endianness are assumed to be byte-level only, even though bitwise endianness is indeed a thing.

### Appendix 3 ignore_flags

There must be a case in which `ignore_flags` causes the test to fail. Since this bitmask is 0b0000, we need a value of `what_bit` that produces a true result. But **any** value of what_bit will produce 0 if *`&`ed with 0000. But `set_message_flags()` seems to allow `ignore_flags` to be set. So maybe when it's set, then we get meaningful values that cause the test to fail and abort the function. For the time being, I'm going to ignore `ignore_flags` until I need it.