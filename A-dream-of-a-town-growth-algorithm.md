Not a serious proposal but some notes of how town growth might work one day, that will almost certainly never be implemented because I don't have the skill or the persistence to implement them.

### 1. New variables
* There is a new or repurposed global/`world` variable, perhaps `growth_factor`
* Each world or possibly city has a vector (or similar container) of tiles suitable for new/re-developments, which we will call `developlist`.
  * This list is discussed in more detail in part 4.
* Each citybuilding (RES/COM/IND) has a new sint variable, which we will call `capital`. For new buildings (including game start), it is initialized at 0.

### 2. Recording capital: changes to the Passenger Generation Algorithm (PGA)
* As part of the Passenger Generation Algorithm, every time a RES succeeds in making a Commuter journey, both the RES and the destination citybuilding increases `capital` (let's assume by 1). 
  * "Making a journey" for this purpose must be when the passenger packet is generated, rather than when the packet reaches its destination, because packets don't record their origin tile IIRC.
  * RES to Factory commutes will increase `capital` for the RES; we assume Factory growth is a separate system and ignore it here.
* If the journey fails because the destination citybuilding in unreachable (either totally or within the time limit), then the origin RES' `capital` is reduced (again, let's assume by 1).
  * In practice, the logic guarantees that more journey attempts fail than succeed, so a final implementation couldn't increase & decrease by 1: the failure reduction needs to be less than the success bonus. This might need to be calculated empirically by keeping a running total of successes or failure in the individual save, or it may turn out to be pretty universal across save games.
* Visitor journeys between RES & COM, COM & COM, IND & IND or COM & IND citybuildings, which represent economic activity, also increase the `capital` of both origin & destination if they succeed and reduce it if they don't.
* RES to RES Visitors journeys do not affect `capital`, because they represent leisure travel which does not affect the economic success of the household.
  * RES & Attraction journeys are also considered leisure travel & ignored.
  * The 'economic activity vs leisure' principle can also be followed be made for Town Halls and any other possible permutations.

### 3. Upward renovation or redevelopment
* If `capital` is higher than (the `level` of the citybuilding + `growth_factor`), then the citybuilding is ready for growth.
  * I think this check is very cheap, so could be carried out every time a tile is picked as an origin tile by the Passenger Generation Algorithm. But that is an optimization decision; this proposal works just as well if this check is carried out monthly or annually or whatever.
  * `Growth_factor` will obviously need to be set by pakset, because AFAIK some paksets might use `level` 1,2,3 and others might use 10,20,30. In the future, as an extension of this proposal, this could also be used to add economic cycles (i.e. `growth_factor` is lower in boom years and higher in bust years).
* The existing `renovation` check is applied. If the citybuilding is going to be renovated, then that happens, and the tile's `capital` is reset to begin the cycle again.
  * A simple implementation would reset `capital` to 0.
  * A more complex implementation might deduct ((new `level` + `growth factor`) - old `level`) from `capital`, so capital is actually spent on the renovation. 
* If the citybuilding fails the renovation check, then we carry out a 'migration' process:
  * A building from the `developlist` is randomly chosen as the destination. 
  * Check whether the redevelopment of the destination building is affordable.
    * Calculate the difference between the destination building's current `level` and (its redeveloped `level`+`growth_factor`). This is the `redevelopment_cost`.
    * If (origin `capital`>`redevelopment_cost`), then continue.
    * Otherwise, look for another target building.
  * Check whether the building is reachable, using the same function that's used for the Passenger Generation Algorithm. 
    * This step and the one above can be swapped later if that's better for optimization.
  * If the destination is affordable and reachable, then:
    * Redevelop the destination building using the existing renovation code.
    * In a simple implementation, reset the origin and target buildings' `capital` levels to 0.
    * In a more complex implementation, deduct `redevelopment_cost` from origin `capital` then copy origin `capital` to the target building and reset `origin` capital to 0.
    * For extra fun, you could spawn passenger packets from the origin building to the destination building. I say packets plural because you'd need different packets if the origin building had more than one class. These could be Visitors or we could even have a new Migrant class of passenger so players could watch the migration happening across their network (if the packet ends up being routed by public transport rather than walking or private car).

### 4. The `developlist`
The `developlist` is a list (technically, a container) of development sites that are suitable for redevelopment by migrants from other citybuildings. Development sites are a new group of citybuildings on certain tiles. Some of them will be chosen from the existing COM/RES/IND citybuildings that we know (and love) already. Development sites comes from three sources: greenfield sites, brownfield sites, and demolition sites.

#### 4.1. Greenfield sites
* These are a key innovation of this proposal. At the moment, when a city expands (moving its city limits outwards), it adds roads. And due to a bug in Simutrans-Extended, it usually immediately fills the sides of those roads with citybuildings, creating square cities. In Standard, the roadsides are gradually filled up, so that cities' edges look naturally ragged. When this happened, it is proposed that the game would no longer add any of the exising city buildings. Instead, it would add a dummy, placeholder citybuilding and add it to the `developlist`. 

##### Dummy citybuildings
The dummy citybuilding have no population and the PGA would be changed so that passengers were not generated to or from it (ideally by excluding it from the list of possible destinations; if not by giving PGA searches an extra chance to find a suitable destination). If a player clicks a tile holding a dummy citybuilding, then then would get the normal Citybuilding Info window, and they would be able to see that was level=0. Dummy citybuildings would be RES, COM or IND. 

###### Graphical representation
The graphical representation of the dummy citybuildings is a matter for pakset maintainers. Most (all?) of the Extended paksets currently have a construction-site graphic that is displayed during map generation ( [pak128.Britain-Ex](https://github.com/MatthewForrester/simutrans-pak128.britain/blob/master/gui/gui128/construction-site.png), [pak128.Sweden-Ex](https://github.com/VictorErik/Pak128.Sweden-Ex/blob/master/Base/Misc_GUI/construction.png), [possibly this for pak192.comic-Ex](https://github.com/Flemmbrav/Pak192.Comic/blob/Standard/pakset/landscape/ground/images/construction.png)), which would be highly suitable. At a minimum, even I could make a citybuilding graphic that was transparent except for pastel-coloured borders, similar to the graphics that *Cities:Skylines* and *SimCity* use to mark development zones on their maps.

#### 4.4 Technical considerations

### 5. Downward renovation or destruction

### 6. Multitile considerations

### 7. Multithreading considerations

