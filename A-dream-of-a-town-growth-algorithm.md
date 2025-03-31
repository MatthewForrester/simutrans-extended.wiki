Not a serious proposal but some notes of how town growth might work one day, that will almost certainly never be implemented because I don't have the skill or the persistence to implement them.

### 1. New variables
* There is a new or repurposed global/`world` variable, perhaps `growth_factor`
* Each world or possibly city has a vector (or similar container) of tiles suitable for new/re-developments, which we will call `developlist`.
  * This list is discussed in more detail in part 4.
* Each citybuilding (RES/COM/IND) has a new sint variable, which we will call `capital`. For new buildings (including game start), it is initialized at 0.

### 2. Recording capital: changes to the Passenger Generation Algorithm
* As part of the Passenger Generation Algorithm, every time a RES succeeds in making a Commuter journey, both the RES and the destination citybuilding increases `capital` (let's assume by 1). 
  * "Making a journey" for this purpose must be when the passenger packet is generated, rather than when the packet reaches its destination, because packets don't record their origin tile IIRC.
  * RES to Factory commutes will increase `capital` for the RES; we assume Factory growth is a separate system and ignore it here.
* If the journey fails because the destination citybuilding in unreachable (either totally or within the time limit), then the origin RES' `capital` is reduced (again, let's assume by 1).
  * In practice, the logic guarantees that more journey attempts fail than succeed, so a final implementation couldn't increase & decrease by 1: the failure reduction needs to be less than the success bonus. This might need to be calculated empirically by keeping a running total of successes or failure in the individual save, or it may turn out to be pretty universal across save games.
* Visitor journeys between RES & COM, COM & COM, IND & IND or COM & IND citybuildings, which represent economic activity, also increase the `capital` of both origin & destination if they succeed and reduce it if they don't.
* RES to RES Visitors journeys do not affect `capital`, because they represent leisure travel which does not affect the economic success of the household.
  * RES & Attraction journeys are also considered leisure travel & ignored.
  * The 'economic activity vs leisure' principle can also be followed be made for Town Halls and any other possible permutations.

### 3. Renovation or redevelopment
* If `capital` is higher than (the `level` of the citybuilding + `growth_factor`), then the citybuilding is ready for growth.
  * I think this check is very cheap, so could be carried out every time a tile is picked as an origin tile by the Passenger Generation Algorithm. But that is an optimization decision; this proposal works just as well if this check is carried out monthly or annually or whatever.
  * `Growth_factor` will obviously need to be set by pakset, because AFAIK some paksets might use `level` 1,2,3 and others might use 10,20,30. In the future, as an extension of this proposal, this could also be used to add economic cycles (i.e. `growth_factor` is lower in boom years and higher in bust years).
* The existing `renovation` check is applied. If the citybuilding is going to be renovated, then that happens, and the tile's `capital` is reset to zero to begin the cycle again.
* If the citybuilding fails the renovation check, then we carry out a 'migration' process. A tile from the `developlist` is randomly chosen as the destination. If the tile is considered suitable, then the 

