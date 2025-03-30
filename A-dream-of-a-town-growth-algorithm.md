Not a serious proposal but some notes of how town growth might work one day, that will almost certainly never be implemented because I don't have the skill or the persistence to implement them.

* There is a new or repurposes global/`world` variable, `karte_t::growth_factor`
* Each citybuilding (RES/COM/IND) has a new sint variable, which we will call `capital`. For new buildings (including game start), it is initialized at 0.
* As part of the Passenger Generation Algorithm, every time a RES succeeds in making a Commuter journey, both the RES and the destination citybuilding increases `capital` (let's assume by 1). 
** "Making a journey" for this purpose must be the passenger packet is generated, rather than when the packet reaches its destination, because IIRC packets don't record their origin tile.
** RES to Factory commutes will increase `capital` for the RES; we assume Factory growth is a separate system and ignore it here.
* If the journey fails because the destination citybuilding in unreachable (either totally or within the time limit), then the origin RES' `capital` is reduced (again, let's assume by 1).
** More journey attempt fail than succeed, so in reality the failure reduction needs to be less than the success bonus. This might need to be calculated empirically by keeping a running total of successes or failure in the individual save, or it may turn out to be pretty universal across save games.
* Visitor journeys between RES & COM, COM & COM, IND & IND or COM & IND citybuildings, which represent economic activity, also increase the `capital` of both origin & destination if they succeed and reduce it if they don't.
* RES to RES Visitors journeys do not affect `capital`, because they represent leisure travel which does not affect the economic success of the household.
** RES & Attraction journeys are also considered leisure travel & ignored.
** The 'economic activity vs leisure' principle can also be followed be made for Town Halls and any other possible permutations.

