# Messages to improve

### In-game English text

1. "Industry: Market has closed, with the loss of 60 jobs...."
2. "Industry: Sheep farm has been upgraded to industry: Sheep farm"
3. "New shipping destination added to Factory Brewery for beer" (it does not start as "Industry" and that word is part of the text string, not the result of a parameter).

### /simutrans/text keys

1. Not listed for English, but in other languages: "Industry: %s has closed down, with the loss of %d jobs. %d upstream suppliers and %d downstream customers are affected."
2. Not listed. Given in code as "Industry:\n%s\nhas been upgraded\nto industry:\n%s."
3. The key is "New shipping destination added to Factory %s for %s"; the text should be "%s now supplies its products to a new industry.", but I see the key not the English text.

### Keys in code

Line numbers are as of commit #210bfad57.

1. simfab.cc ~fabrik_t() L1082
2. simfab.cc new_month() L3482
3. simfab.cc add_supplier() L4268, with a parallel message in L4270 (presumably used when a Factory only has a single output, but haven't checked). Maybe the English text is only for that message.

# Plan

### Desired key and new parameter

1. "Industry: %s near %s has closed down, with the loss of %d jobs. %d upstream suppliers and %d downstream customers are affected." Second %s is the city/town name.
2. "Industry: %s near %s has been upgraded to industry: %s." Second %s is the city/town name.
3. "New shipping destination added to Factory %s near $s for %s" Second %s is the city/town name.

Stretch goal: Use regions, not cities, as the new string when the industry is outside a city.

Extra credit: Use "in %s" for factories in cities and "near %s" for those outside.

Fallback goal: Use "in %s" rather than "near %s" only when the factory is in a city, otherwise use the current string as a fallback.

### Strategy (working backwards from string)

The string variable is a pointer `*stadt_name` to the the natural-language town name.
The pointer is a `const char` is set by calling `get_name()` with the arrow operator on a pointer `*stadt`(?) to the town object.
The ternary operator is used to provide a fallback if `*stadt` is NULL because no town has yet been created.
The pointer `*stadt` is set by calling `welt->find_nearest_city()`§ using an existing pointer to the 2D coordinates of the factory OR by using the member function `get_2d()` on an existing pointer to the 3D co-ordinates of the factory.

§ "Searches and returns the closest city but prefers even farther cities if within their city limits"

### "Entry point" i.e. a pointer that we can use to access the factory object we are interested in

1. Because this is a destructor function, we can use `this`, either explicitly or 'hidden `this`'
2. As this is in a member function, I think we can just call the other member functions directly on the appropriate object?
3. The parameter variable `fab` is a pointer to the factory.

### Useful member functions and variables

1. `public const char* stadt_t::get_name() gives `stadt_t::name`
2. `private stadt_t*  fabrik_t::city` "This is the city within whose city limits the factory is located. NULL if it is outside a city. This is re-checked monthly."
3. `public stadt* fabrik_t::get_city()` returns `city`
4. `private stadt_t* fabrik::check_local_city()` gives NULL if not a city. This checks from first principles, so prefer the getter.,
5. `stadt_t* karte_t::find_nearest_city(koord,` irrelevant `uint32)`, appears to return NULL if not city can be found
6. `private koord3d fabrik_t::pos` "Position of a building of the factory." but NB 3D not 2D so unsuitable for find_nearest_city()
7. `public koord3d get_pos() const` returns `pos`
8. `public koord koord3d::get_2d()` returns the 2D version of a koord3d
9. `private gebaeude_t* fabrik_t::building` is a pointer to the building that is the factory 
10. `public gebaude_t* access_first_tile()`

### Logic (plain English)

```
if (this factory has a city) { print "in %s" string }
else { look for nearest city
     if (nearest city not NULL) { print "near %s" }
     else { print existing string }
      }
```

### Forum post

When a Factory opens, closes or changes its contracts, Simutrans-Extended posts a message. But only the chain extension messages mention the location of the industry. In other cases, you don't know whether or not that Factory is near your network, so you have to check every such message. On a large map, there can be dozens of messages just for one month and checking every one isn't particularly fun:

![](https://i.imgur.com/igaY4N6.png)

PR#???? is a small patch that adds locations to more of the industrial messages. If an industry is inside a city, it will state that, and if not it will use the nearest city:

![](https://i.imgur.com/HeQuq6y.png)
![](https://i.imgur.com/nFnbddN.png)

If it can't find any cities then it will fall back to the existing messages.

Following the practice of other recent patches, I have added the new strings (but not the fallback ones) to `text/en.tab`.

I have also asked for a SimuTranslator login. I couldn't find a tutorial explaining how to add texts that should be translated ("base texts"?), but I guess from https://forum.simutrans.com/index.php/topic,16696.0.html that I should just add a new .dat file to the root of the repo in the same format as the others. Is that correct?