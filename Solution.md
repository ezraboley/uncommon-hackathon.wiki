# software
A web-based application which can be reached from any device.
User side: Opening screen is a search bar with the option to do a local scan without needing to type in anything. Once a query is made, you can cycle through your options or just take the first one listed (/this is a possible point of clutter: providing the user with too many options/). Cycling through is possible by viewing locations on the overview map. This shows only high level information such as price range and available spots. By selecting a location, a close-up of the spot or lots comes to view, together with its detailed information (co-located assets, availability period, safety level, fining rate, towing grace period). Once a spot is chosen, the app takes you to a payment page. You pay and park.

# hardware
Our system needs to always be aware of spot availability. Therefore a hardware side is proposed which senses vehicle presence and feeds our software model to achieve accurate representation of reality. This sensor would come in the shape of a thick rubber mat (few cm's) which is permanently attached (glued, vulcanised with tar) to the spot. The overlay is in such a way that a car cannot fit the parking spot without having one tyre resting on the sensor mat. Moreover this system should not be battery based. Instead we harvest energy from the car which drives up on the mat, weighing down an internal mechanism which drives a small generator to power the circuit by a sufficient amount to broadcast the state change (available --> occupied). By driving off the mat, the mechanisme is released (some kind of spring effect) which again generates sufficient energy to broadcast the state change (occupied --> available).

# revenue model
* different prices for different spots
based on historical availability (not current) and based on safety rating
* transparent pricing up front: spot x for y time costs z USD
if you return _too late_: 1) option to extend at an increased rate 2) if no response -> fine which scales supralinear (e.g. exponentially) with time. if you return _more early_: reduced rate refund for the time left in your slot
* income from city for access to anonymized parking data
based on pay per 'snapshot' or a continuous subscription
* income from towing agency for directly linking to clients
owners would get notifications for long term time slot violators and suggest to have a towing agency come over. Handling everything directly with the towing agency so the owner isn't bothered with it.
* income from large goods delivery clients --> use spot as a drop-off point for pallets, containers,...
since a lot of spots will be privately owned, this is a feasible solution for anyone needing big deliveries