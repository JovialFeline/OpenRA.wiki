As I replay RA '96, I am jotting down how some mission scripts and such have noticeable differences from their OpenRA counterparts, for when/if a campaign overhaul happens. Will sort into mission pages if needed. I'll try to omit teeny tiny stuff like how teams are built by bots, where it's close enough and done differently for ease of coding/maintenance (or because of features missing like Five to One's base persistence).

Time scale note: a "moment" is 3 real-world seconds at Red Alert's usual 5/7 speed by my reckoning, which seems the basis for OpenRA's speed. While the guides and editor may note the time span as 6s, this appears to be measured at the (painfully slow) 3/7 speed.

## General
- Fire Sale behavior is often missing from ORA.
- Dogs are slower, which is easy to appreciate when Spy missions are involved even if the Spy himself is slower too. Infiltration is notable for slowing dogs.

## Allies

### 03 (Dead End)
Noted on B:

- Heal crate under Forward Command (`FCOM`).
- Different paratrooper setups (like `E1`, `E2`, `E2`), but this is small potatoes to Tanya.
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
- More than one wave of soldiers make their way to Tanya.
- There's a (pointless?) Chinook reinforcement if the Radar Dome is captured. It's the same Chinook reinforced when Tanya kills all the SAM Sites.

Noted on B:
- Paratroopers, and an LST landing group (Waypoint 49).

### 06 (Iron Curtain Infiltration)
Noted on A:
- While not scripted exactly, infiltrating the Radar Dome grants vision from dog patrols. Handy.
- A good deal of the early Soviet soldiers are focused on hitting buildings and nothing else.
- "First objective met" speech upon infiltration. Also a speech upon failure.