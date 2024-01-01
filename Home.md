As I replay RA '96, I am jotting down how some mission scripts and such have noticeable differences from their OpenRA counterparts, for when/if a campaign overhaul happens. Will sort into mission pages if needed. I'll try to omit teeny tiny stuff like how teams are built by bots, where it's close enough and done differently for ease of coding/maintenance (or because of features missing like Five to One's base persistence).

Time scale note: a "moment" is 3 real-world seconds at Red Alert's usual 5/7 speed by my reckoning, which seems the basis for OpenRA's speed. While the guides and editor may note the time span as 6s, this appears to be measured at the (painfully slow) 3/7 speed.

## General
- Fire Sale behavior is often missing from ORA.
- Dogs are slower, which is easy to appreciate when Spy missions are involved even if the Spy is slower too. ORA's Infiltration is notable for slowing dogs.
- On the other hand, dogs with Area Guard orders have [a wide guard range](https://github.com/JovialFeline/OpenRA/assets/4985264/14aa964a-46ab-4728-9310-78bfb8833114) covering ~9 cells (the range is set to 7).
- Air units, Allied artillery, and infantry seem weak for the cost. I don't miss that aspect.
- Teams will (always?) wait for all currently alive members to arrive at a waypoint before moving on to their next order.
- SAM Sites don't require power, whereas the AA Guns do. I doubt it will come up much, but the SAM Sites in Negotiations and Allies 11 seem placed with unpowered operation in mind.

## Allies

### 03 (Dead End)
Noted on B:

- Heal crate under Forward Command (`FCOM`).
- Different paratrooper setups (like `E1`, `E2`, `E2`), but this difference is small potatoes to Tanya.
- The truck moves when damaged, rather than when Tanya's near. The truck moves conspicuously close to the barrels through waypoints, instead of smartly pathing to the road.
![DeadEnd_B_Truck](https://github.com/JovialFeline/OpenRA/assets/4985264/a8e01bc0-b739-43f9-a479-25846e5d819d)

### 05 (Tanya's Tale)
- Spy mission is timed. I don't mind the ORA version lacking a timer, for what it's worth.
- Engineers are enabled while Rocket Soldiers are disabled. Heavy Tanks are originally available to build as soon as the factory is taken but these bases have Service Depots to capture too (and ORA Engineers won't have to wait on their comrades to weaken the structure).
- USSR begins autocreation 100 moments (~5min) after a Refinery is built, not 60s after the LST reinforcements.
- The USSR makes some use of a Minelayer on A & C.

Noted on A:
- USSR can decide to suddenly produce Yaks and fly them at Tanya once the Spy infiltrates, almost guaranteeing her death and my annoyance. Weird.
- A wild destruction trigger that trips when destroying a Power Plant in the west-most base area _if_ the Forward Command is dead first.
- More than one soldier wave makes its way to Tanya.
- There's a (pointless?) Chinook reinforcement if the Radar Dome is captured. It's the same Chinook reinforced when Tanya kills all the SAM Sites.

Noted on B:
- Paratroopers, and an LST landing group (Waypoint 49).

### 06 (Iron Curtain Infiltration)
Noted on A:
- While not scripted exactly, infiltrating the Radar Dome grants vision from dog patrols. Handy.
- A good deal of the early Soviet soldiers are focused on hitting buildings and nothing else.
- "First objective met" speech upon infiltration. Also a speech upon failure.

### 07
- I'd like to patch up the difficulty on the ORA version and call it a day.

### 08 (Protect the Chronosphere)
Noted on B:
- Some Grenadiers will set a flare near a gem patch (Waypoints 78 & 79), which will send an LST to unload troops at Waypoint 80.
- Autocreation does not begin until 40 moments (~2min) after USSR has built a Refinery. USSR doesn't start constructing buildings until 40 moments after Greece has deployed their Construction Yard. Construction can also start if the USSR base is attacked.
- The `MISS` on the island can't be repaired/captured, though there is a trigger to send Longbow teams (from England) at the Soviets if it's done. I'm told this was enabled in the remaster.

### 09 (Extract Kosygin)
Noted on B:
- Among other things, USSR autocreation is delayed until tagged patrols or buildings are attacked. This was pretty relaxed.

### 10a (Suspicion)
- Supply Truck has a patrol path that takes it near the edge of the Allied base (Waypoint 16). ORA truck seems to have a custom ID but no such patrol. This seems intentional because the starting position is way different.
- A V2 duo is ordered to attack the tree at Waypoint 26. Maybe as a hint toward the tree path in the corner?
- The mines near the command center do scratch damage at best to the Missile Silos. In ORA version, it's possible for the mine detonations to destroy a silo and trigger defeat.

### 10b (Evidence)
- It's possible for the Mammoth Tanks coming in to goof and attack before they've come to a halt.
- Speaking of, the tanks coming in at all.
- Engineers are team GoodGuy and can't trigger Tanya (or anything other than consoles), which sucks.
- Dogs' guard range can make a Spy feel useless for scouting unless friendly rifles are nearby.
- Enemy infantry can block a Spy from entering their cell.
- Whatever system they have to queue speeches is extra obvious here at the end. Works great.
 - "Control center deactivated. Objective met. Mission accomplished."