Notes made during an RA '96 replay of differences between the campaign and what's in OpenRA. There is occasional poking in a map editor if something catches my interest, but this is not a proper deep dive. This is not a to-do list either (because at least some of these things have been intentionally changed or left out), but might be handy if/when an overhaul is done.

I want to omit things that are done differently for ease of coding/maintenance (how bots produce teams, and the cool use of skirmish AI for Soviet-05) or stuff that will have to wait for a feature if it ever gets done (like Five to One's base persistence).

A timing note: I use the word "moment" to talk about triggers and timers. At Red Alert's usual 5/7 speed, each moment is 3 real-world seconds long by my reckoning. While the original guides note the span as 6s, that seems to be measured at the painfully slow 3/7 speed. The 5/7 speed appears to be the basis for OpenRA's own speed, so expect ORA timers to be `moments * 3` or close to it.

# General
## AI Behavior
- The AI tends to have idle units defend their structures (and Ore Trucks) that are attacked, and this isn't always the case in ORA. `soviet-02` works as an example. Source code for this [can be viewed here](https://github.com/electronicarts/CnC_Red_Alert/blob/main/CODE/TECHNO.CPP#L4626).
  - This can have unintended effects, like Stavros attempting to defend invincible Chronospheres in Mousetrap.
  - Structures with weapons won't call for help.
  - Attacks by aircraft, defense structures, or dead units don't trigger this.
  - Demolish can trigger a response.
- As in Tiberian Dawn, heavy vehicles will often attempt to crush infantry [if conditions allow for it](https://github.com/electronicarts/CnC_Red_Alert/blob/main/CODE/UNIT.CPP#L1125).
  - This includes Ore Trucks, which are sometimes triggered to Hunt (by fire sales in particular).
- Mines are sometimes used, either by the mapper or a Minelayer. When placed, the AI will often avoid them as if they are solid barriers. This is true even if the mine is hostile and they _should_ have no idea it exists.
  - An extreme example of this is an LST that refuses to unload onto a mined beach. ![BeachMineStrip](https://github.com/JovialFeline/OpenRA/assets/4985264/b1ec0657-6f20-4301-8441-d3d0b856c74a)

## Scripted Stuff
- Fire sale behavior is often missing from ORA. When a [mission triggers this](https://github.com/electronicarts/CnC_Red_Alert/blob/main/CODE/TACTION.CPP#L635), the bot [will sell all buildings they own and any remaining units are ordered to Hunt](https://github.com/electronicarts/CnC_Red_Alert/blob/main/CODE/HOUSE.CPP#L4733). This hunt order [cancels previous assignments given to the unit](https://github.com/electronicarts/CnC_Red_Alert/blob/main/CODE/HOUSE.CPP#L7342).

- https://github.com/JovialFeline/OpenRA/assets/4985264/9a50a4f4-b1db-4199-be7c-c35fcf85db24
  - Teams will (always?) wait for all living members to arrive at their current goal before moving on to the next order. This is more obvious with mixed infantry/vehicle teams.

- https://github.com/JovialFeline/OpenRA/assets/4985264/9109c2c2-a329-4a00-9c49-ffaf6eb0d669
  - Chrono Tanks that shift in as reinforcements really _do_ shift and begin with no charge.

- Barrel explosions often trigger a self-destruct of nearby structures, and some of these are left out in ORA missions. Lesson in Blood (at the church), Sarin Gas 3: Controlled Burn (at the northern base), and Fall of Greece 1: Personal War (at two different power plants) are examples.

- It's common that maps include units with orders like Hunt or Sticky attached, rather than the default Guard.
  - These units won't be recruited for teams, such as the ones used for patrols or attack waves. They can still be affected by Hunt orders given by fire sales or an All To Hunt trigger.
  - Units set to Area Guard [can move some distance to intercept intruders](https://github.com/electronicarts/CnC_Red_Alert/blob/main/CODE/FOOT.CPP#L949) before they return to their starting point.
  - Sticky units avoid movement even if damaged. A Defend stance should give similar behavior.

## Unit/Structure Differences

- It appears impossible to order vehicles to crush neutral infantry. This is not the case in ORA, where infantry can be crushed by non-allied vehicles.

- Dogs are slower, which is easy to appreciate when Spy missions are involved even if the Spy is slower too. ORA's Infiltration is notable for slowing dogs.

- https://github.com/JovialFeline/OpenRA/assets/4985264/1569a89d-f9cb-445d-a4b8-75c83a4fb7db
  - On the other hand, dogs with Area Guard orders have a wide guard range covering ~9 cells. (The rules have it set to 7 but the calculations may be different than in ORA.)

- Chrono Tanks can attack aircraft and do better than Mammoth Tanks in that role.
- SAM Sites don't require power, whereas the AA Guns do. It may not come up much, but some could be placed with unpowered operation in mind.
- Hospitals can't be captured. (Shock Therapy is an uncommon example where player Engineers would otherwise have access.)
- Medics can heal through concrete walls. It doesn't come up much because their range is short anyway. The ORA one with longer range has their "bullets" blocked.
- Engineers can not repair bridges or capture defenses.
- Mechanic repairs are _fast_ at roughly ~5x the "heal" strength.

# Allies

## 01 (In the Thick of It)
- Some (overkill) reinforcements for Greece: two Rangers show up once the base is approached.
- The (two) lab guards, Radar Dome guard, and Grenadiers by the barrels all have Sticky orders. The rifle guy just east of the lab has Area Guard orders.
- As insurance, a barrel is triggered to explode when a particular Grenadier is killed.
- Cruiser reinforcement is slightly different and done in pairs. The pairs spawn 4 and then 5 moments after Einstein is freed.
- Other infantry can enter the helicopter. This has the potential to soft-lock the mission because a helicopter too full to load Einstein can't be ordered to unload.
- There are no alarms, or speech notifications for Einstein's freedom and rescue.

## 02 (Five to One)

- The owner of the convoy path guards, BadGuy, will Hunt along with USSR once the Soviet base is destroyed. This is done through a fire sale, so even Soviets with Sticky orders will Hunt.
- Greece has a silly amount of reinforcements. A Ranger and 3 Rifle Infantry are reinforced when 3, 10, 30, 60, and 120 moments have passed. They also reinforce when Greece builds their first Power Plant, and again when Greece builds their first refinery. ORA is more modest and reinforces this team twice (or thrice on Tough Guy, where this team replaces the MCV).
- Some barrels by the start area will self-destruct when the nearby Grenadier with Sticky orders is killed. (This gets goofy if he's on the other side of the map because of the fire sale.)
- No flak units, of course.
- The original Rifle Infantry get to show off how quickly they can destroy structures. It might be nice to throw in some Rocket Soldiers for ORA's Tough Guy difficulty in some way. Tiberian Dawn's first Nod mission in ORA seems to do a similar thing for the same reason.

## 03 (Dead End)
- Doesn't have those neat alarm triggers.

Noted on A:
- Paradrop is `E1, E1, E2`.
- Unlike B, no map reveal when the Radar Dome is captured.
- The Forward Command's death triggers a self-destruct for the base's power plants. Tanya's Tale (A) does a similar thing later.
- A pair of soldiers Hunt their way to Tanya at the start. One near Waypoint 12 starts with a Hunt order, and the other at Waypoint 1 is ordered through a trigger (`set1`). The second in ORA basically has Area Guard orders, which is a close match.
- No Grenadiers unload from the LST.
- Near the laboratory building, there is a ford next to some barrels. The V2 launcher is set to fire on these barrels when Allies approach the ford, though it is ignored because the barrels are on the V2's team.

Noted on B:
- There's an unmarked timer (`2lng`) that could fail the mission. Original Tanya can't demolish tanks and at 350 moments, three Heavy Tanks are spawned near the last bridge to Hunt.
- Heal crate under the Forward Command.
- Different paratrooper setups (like `E1`, `E2`, `E2`), though this difference is small potatoes to Tanya.
- The "sabotage" capture can mean picking two buildings to capture, or capturing and selling one for infantry to weaken structures first.
- ![DeadEnd_B_Truck](https://github.com/JovialFeline/OpenRA/assets/4985264/a8e01bc0-b739-43f9-a479-25846e5d819d)
  - The truck moves when damaged, rather than when Tanya's near. The truck moves conspicuously close to barrels through waypoints, instead of using the road for speed.
- The firing squad is given Harvest orders at the start to freeze them in place. Once their leader is killed, they will abandon those orders to Hunt.

## 04 (Ten to One)
- USSR starts a fire sale once they lose their Barracks, War Factory, refinery, and Construction Yard.
- Doesn't have the neat convoy or that objective.

## 05 (Tanya's Tale)
- The Spy's mission is timed. I don't mind its absence in ORA, for what it's worth.
  - A quirk of the A and C maps is that this countdown continues until Tanya leaves the map.
  - The B timer is 150+1 moments long, while the others are 300.
- Engineers are enabled while Rocket Soldiers are disabled. Heavy Tanks are originally available to build as soon as the factory is taken but the A & C bases have Service Depots to capture too (and ORA Engineers won't have to wait on their comrades to weaken the structure).
- USSR makes some use of a Minelayer on A & C.
- The speeches for Tanya's freedom and evacuation are oddly different in each map.
  - A: "Tanya rescued" once the helicopter evacuates Tanya. There is no speech triggered by infiltration.
  - B: "Tanya freed" after the prison is infiltrated. There is no speech for her evacuation.
  - C: "Tanya freed" after the prison is infiltrated and "Tanya rescued" for the evacuation.
- The Allied reinforcement speeches are more specific than usual. A and C use "Allied reinforcements have arrived from the north." B uses the south line.
- There are some death sounds mixed in with Tanya's shooting rampage.

Noted on A:
- USSR can sometimes decide to produce Yaks early and fly them at Tanya once the Spy infiltrates, almost guaranteeing her death. The production's cause is unclear to me.
- The eastern gate does not have a dog and handler.

- https://github.com/JovialFeline/OpenRA/assets/4985264/172156a0-6316-41fe-8310-00535d36d3e5
  - A wild destruction trigger that trips when destroying a Power Plant in the west-most base area _if_ the Forward Command is dead first.

- More than one soldier wave makes its way to Tanya.
- There's a (pointless?) Chinook reinforcement if the Radar Dome is captured. It's the same Chinook reinforced when Tanya kills all the SAM Sites.

Noted on B:
- USSR begins autocreation 100 moments (or ~300s) after a refinery is built/captured for the player, not 60s after the LSTs reinforce.
- Paratroopers, and an LST landing group (Waypoint 49).

Noted on C:
- Freeing Tanya is less bombastic than A/B. She does not go on a rampage inside the prison or blow it up, but simply leaves.
- Tanya can attract the (unscripted) attention of some idle USSR vehicles if she attacks the prison. The nearby SAM Sites don't have this problem because they're owned by BadGuy.
- 70 moments after the northern base is attacked, USSR can reinforce a pair of Heavy Tanks by LST to the nearby beach (Waypoint 19). This is canceled if the Sub Pen is killed/captured before that time.

## 06 (Iron Curtain Infiltration)
- Since they have the same owner, infiltration of the first Radar Dome makes patrols by the Soviet Tech Centers share vision. Handy. ([This does not continue](https://github.com/electronicarts/CnC_Red_Alert/blob/main/CODE/BUILDING.CPP#L1303) if the structure is captured or removed afterward.)
- Greece starts with 8500 in cash, not 5000.
- "First objective met" speech once a Spy grabs the Iron Curtain data. There's also a speech upon failure ("Objective not met").
- USSR can begin a fire sale if their refinery, War Factory, and Construction Yard are wiped out. To prevent this sale from "destroying" the centers and failing the mission, this is skipped if the spy objective is unfinished.
- Airfields are buildable with a captured Construction Yard.

Noted on A:
- A good deal of the early Soviet soldiers are focused on hitting structures and nothing else. If given simple Hunt orders, they would usually retaliate when attacked.

Noted on B:
- Most tanks in '96 would roll through mass infantry with glee, but the Soviet tank by the starting area has Sticky orders.

## 07 (Sunken Treasure)
- Lots of differences. I'd like to patch up the difficulty on the ORA version and call it a day.

## 08 (Protect the Chronosphere)
- Bombers only target power plants.
  - [PR 21970](https://github.com/OpenRA/OpenRA/pull/21970) has mostly changed ORA to this behavior, but Hard enables targeting other structures.

Noted on A:
- A heal crate sits under the Allies' Radar Dome.

Noted on B:
- Some Grenadiers will set a flare near a gem patch (Waypoints 78 & 79). Afterward, an LST will unload troops at Waypoint 80.
- Autocreation does not begin until 40 moments after USSR has built a refinery. USSR doesn't start constructing buildings until 40 moments after Greece has "built" their Construction Yard. Construction can also start if the USSR base is attacked.
- The `MISS` on the island can't be repaired/captured, though there is a trigger to send Longbow teams (from England) at the Soviets if it's done. I'm told this was enabled in the remaster.

## 09 (Extract Kosygin)
- Among other things, USSR autocreation is delayed until tagged patrols or buildings are attacked. This felt relaxed.
- USSR does not treat Kosygin's owner (BadGuy) as an enemy, while Turkey's dogs certainly do.
- Turkey has control of the dogs in each map, whereas ORA dogs are owned by USSR.
- ORA has two patrol dogs for the southern gate start outside the trees. Functionally, this doesn't change much. Guessing this was so the dogs were easier to spot/tweak in the editor.

Noted on B:
- Turkey's dogs may require force-fire to kill; they're mutually allied with Greece. On A, they are friendly to Greece but Greece treats them as hostile.

## 10a (Suspicion)
- An enemy Supply Truck has a patrol path that takes it near the edge of the Allied base (Waypoint 16). The ORA truck is set up with an ID but no patrol. This seems intentional because the starting position is way different.
- A V2 duo is ordered to attack the tree at Waypoint 26. Maybe as a hint toward the tree path in the corner?
- The command center isn't repaired when damaged (but the anti-personnel mines also do less damage to the structures).

## 10b (Evidence)
- It's possible for the incoming Mammoth Tanks to attack before they've halted with Sleep orders.
- Speaking of, the tanks coming in at all is a difference.
- Engineers are team GoodGuy and can't trigger Tanya (or anything other than consoles), which ended a run that was already unfortunate.
- Dogs' guard range can make a Spy feel useless for scouting unless friendly rifles are nearby.
- Enemy infantry can block a Spy from entering their cell.

- https://github.com/JovialFeline/OpenRA/assets/4985264/62361b11-d4eb-4ff1-b6d2-9acb6e65c868
  - Whatever system they have to queue speech is extra obvious here at the end.

# Soviets

## 01 (Lesson In Blood)
- The house just north of the flare spawns civilians when attacked, just as the "Hay House" does.
  - Civilians fleeing houses are also ordered to Hunt infantry.
- A paradrop is done if USSR loses five units. If the total becomes ten, _another_ paradrop is done.
- The fleeing Ranger attacks a bridge barrel to cause the first explosion.
- An odd trick is used on some civilians circled around a barrel. They begin with Harvest orders so they won't wander or retaliate.

## 02 (The Thin Red Line/Guard Duty)
- The Allies lack any autocreate teams.

Noted on A:
- The bridge guy doesn't commit to crossing on his own, but I may prefer the ORA version.
- The Allies have a fire sale once all their non-defense structures are lost. (Specifically when Greece loses all buildings; GoodGuy owns the turrets.)
- A lone rifle is reinforced at the tent once it is attacked.
- Trivia but there are unused LST teams that unload at the beaches near the Soviet base. They could be fun to enable for a Hard addition alongside other things.

Noted on B:
- The Allies have a fire sale once they no longer have "factories". [This specifically means](https://github.com/electronicarts/CnC_Red_Alert/blob/main/CODE/TEVENT.CPP#L340) no Construction Yard, War Factory, Airfield, or either Barracks type.
- The transport TRUK starts near the corner church rather than the enemy Construction Yard.

## 03 (Covert Cleanup)
- Dogs aren't nearly as quick and likely to kill the spy early. In ORA, the dogs are able to reach him as he runs from the first church.
- Some Allied soldiers are easier to bait because of Area Guard orders.

## 04 (Behind The Lines)
Noted on A:
- There's a bit more to the help called by civilians (who must escape to call it), including an APC and Chinook both full of Rocket Soldiers. The help is skipped if the Radar Dome has been killed.
- Among other things, killing the Radar Dome will reinforce an APC full of Rifle Infantry that unloads near it.
- Missing crates. Cash at the church and a heal directly east of that at the red house.
- 10000 starting cash rather than 5000.

Noted on B:
- 6000 starting cash rather than 5000.
- Heal crate under the village church.
- While the A side has no speeches, B has a few.
  - "Allied reinforcements have arrived" whenever a Radar Dome team arrives.
  - "First objective met" once the dome is destroyed.
  - "Second objective met" once Greece is wiped out.
- Greece starts a fire sale once the starting War Factory, Barracks, Refinery, and Construction Yard have been destroyed. (Only the Barracks and Refinery are flagged for rebuilding.)

## 05 (Khalkis Island/Distant Thunder)
- The first Allied base builds Thief pairs. The island base also tends to do this.
- An enemy LST can unload on the most southeastern beach.
- Patrolling Destroyers tend to rocket the player base on land as they sail by, rather than commit to an attack.
- There is a steel (heal) crate on a small island, easily gathered by paratroopers.
- The Allies use a Minelayer in the northwest corner, and a duo on the main island.
- The owner of the northern base, Greece, starts a fire sale once the Turrets and refinery are lost.
- Greece will reinforce an APC from the northern road 100 moments after its Barracks and Construction Yard are lost. This APC is full of Engineers with orders to capture buildings near their unload point.
  - If Greece's Construction Yard was captured, the APC will move toward it and unload there.
  - If Greece still has their Construction Yard, the APC will move toward the player's start to unload.
- The second USSR MCV comes from the starting road.
- Speech for the Radar Dome capture ("First objective met") and clearing of Allies ("Second objective met").

## 07 (Core of the Matter)
- https://github.com/JovialFeline/OpenRA/assets/4985264/6d143800-c055-4bcb-b5b0-93f2e780fda5
  - The lab structures tucked in the north pockets are each set to explode with a reveal at 97 and 147 moments. Each explosion cuts the mission timer by 50 moments (or 5 in-game minutes). The western lab is bugged and will not explode, yet the timer shortens as if the explosion is successful.

- The security room's console does nothing.
  - A `BOOM` footprint there is set to destroy an object that does not exist: `BRL1`.
  - If any Pillbox or Flame Tower dies, the rest follow suit. Curiously, two of the prisoner guards will also die.
  - Flame Towers near Tanya spring up once all the coolant stations are used.
- The final console can be used by non-Engineers, including dogs.
- If the starting USSR soldiers all die **at any point**, the mission fails.
- The intro's timing is less forgiving (and starts with the "Run for it!" text). A Pillbox firing sound also seems to be triggered at the start, but I hear nothing.
- The (green) flares at the reactor's core are spawned by each coolant station's activation.

- https://github.com/JovialFeline/OpenRA/assets/4985264/6f2ef02c-021e-4d84-aa7f-6dacdde8267f
  - Rocket Soldiers try to use the first barrel cluster as a trap, then move back to repeat this with the second cluster.
  - The rockets will not retreat if a line in the crate maze has been crossed, slightly north of the crate maze guard.
  - They will also not retreat if they are the ones to detonate the barrels, but this does not seem intended.

- The prisoner guards are ordered to Area Guard and can be baited into a firing line. The same goes for the dog guard.
- Mobbing Tanya with slower RA1 dogs is trickier, but doable.
- The guard by the crate maze will eventually make their way back to the hostage room. Upon arrival, they shoot a barrel near the hostages to trigger defeat.
- The guard closest to the steel crate in the security room has Harvest orders; he is doomed to stand idle even while attacked. He was skipped in the first ORA version, and I don't think that was an accident.
- The remaining security room guards have Sticky orders, aside from the one near barrels. That particular guard will blow up the closest barrel if the nearby reveal trigger is activated.

## 08 (Elba Island)
Noted on B:
- https://github.com/JovialFeline/OpenRA/assets/4985264/c616f493-cf31-425f-815d-49bb80f5b21c
  - The LST reinforcements are brought in by civilians that can head to beaches and drop signal flares.

- The Church will spawn civilians when first attacked rather than an ambush.
- The Allies use a trio of Minelayers.
- Germany will often train a Thief duo alongside some rifles. Greece trains some as well.
- Greece will sometimes train Flamethrowers, because reasons.

## 09 (Liability Elimination)
- After 140 moments, an Allied APC will reinforce from the northern edge to unload near Forward Command. The unloaded Engineers have orders to capture nearby structures.
- Germany's base is set up by an MCV from the north, rather than set as a pre-built.
- Greece will produce some tanks and infantry.
- Greece makes use of a Minelayer, especially along the NE bridge. The bridge mines are pre-placed in ORA.
- The truck can be cheesed with parabombs or paratroopers.

## 10 (Overseer)
(Smitty and pchote have covered other details.)
- Like a lot of structures, the Allied Barracks and nearby power plants are flagged for sale when health is low.
- No timer until the Construction Yard is killed/captured, or until Soviets move west of that base. With the Barracks' sale flag, this seems intended to prevent the Soviets from producing infantry without an active timer.
- If the timer has already started, its time can be reset from the other start event. Oops.

## 11 (Sunk Costs)
Noted on A:
- Greece has a Chinook full of Rocket Soldiers unload near an ore patch. It's reinforced at 405 moments.
- Another Chinook unloads Engineers that seek unit producers or Construction Yards. It's reinforced at 660 moments.
- Two Minelayers can appear to mine the eastmost ore patch.
- Two money crates on the small NW island. Easily grabbed by paratroopers once they're sighted (if the plane chooses a good path anyway).
- Some rubble near the ambush point is (unintentionally?) passable here, but not in ORA.

## 13 (Capture the Chronosphere)
Noted on A:
 - USSR has access to Iron Curtain.

# Counterstrike Allies

## Fall of Greece 1: Personal War
- Tanya is required for Stavros to have a chance, but her death itself does not trigger defeat. This is consistent with some other expansion missions like Sarin Gas 2: Down Under or Time Flies. In Negotiations, she is permitted to die once reinforcements arrive. On the other hand, defeat is triggered by her death at any time in Caught in the Act. It depends on the author, I guess. _\*shrug\*_
- The two Mammoth Tanks waiting near the beach (Waypoint 43) have Sticky orders. The ORA ones can be provoked into hunting by the USSR nuke dropped nearby.
- The island is not as fancy.
- The power plant by the southern Tesla Coil is triggered to self-destruct when the nearby barrels explode. The owner of the plant and coil, BadGuy, starts a fire sale once they have low power.
- England starts a fire sale once their Allied Barracks is lost.

## Fall of Greece 2: Evacuation
- Each town can be attacked after a certain time is reached, rather than reinforced as a response to the Allies moving nearby. The order is NW -> NE -> SW -> Center, and each attack is done by a Heavy Tank with a handful of Flamethrowers. The NW village's attack is skipped if the Allies have already reached that town.
- The Soviets can send LST teams to the evacuation island, though this is deep into the mission at 900/1400 moments (45/70 minutes). Rifle Infantry are paradropped on the island once civilians from the NW and NE towns have unloaded there.
- The AA Gun specifically is disabled for some reason (along with APCs).
- Tesla Tanks are absent.

## Sarin Gas 2: Down Under
- The Flame Towers' tighter range (v. ORA) means wall hugging is less necessary near the start.
- Three infantry from the first intersection would normally rush the start area. ORA simply has two pre-placed units at the start.
- No officer in the NW-most console area.
- Tanya idly yells in her cell and it's dumb/great.
  - As in Fall of Greece 1: Personal War, her death in the original mission does not trigger defeat.
- After the Spy is done with their truck, the investigating dog does this:
  - Move to the truck and play a whine sound.
  - After 3 moments, play an anger sound and move to Waypoint 8.
  - Once settled, the dog is given Area Guard orders. If an enemy approaches within ~9 cells, the dog will basically attack-move to their position. This means the dog can be lured by rifles that move close enough to trigger the gas room reveal.
- The Grenadiers in the gas room are killed in stages. The NE group is the first, followed by SW, NW, and SE.
- The hangar Tesla Coils persist unlike the previous ones (and give a rare opportunity to see an Attack Dog zapped).
- The non-Tanya prisoners:
  - Dogs guard the prisoners. The dogs here do _not_ have Area Guard orders and will only be alerted when in close range.
  - Once Greece is close enough to the prisoners, the nearby General is ordered to shoot the explosive barrels and begin executions. As the barrels explode, the nearby troops will Hunt.
  - Executions are done as the General walks through the cells counterclockwise. A suppressed gunshot sound will trigger as the prisoner falls dead. (This feels odd when he uses a wimpy civilian pistol for self-defense later).
  - Stopping the executions before the Medic or Spy die is easier if Tanya is freed first.
- The hijacked Mammoth:
  - Like the Spy truck, it's an enemy unit given orders.
  - Once the Mammoth is ready to ram the Flame Towers, the Soviet infantry in that hall are ordered to patrol toward the same goal. Most will be wiped out by the explosions that follow.
  - After the Mammoth drives into the Flame Towers and explodes, the scientist truck is quietly destroyed. (If the scientist happens to be inside the truck at this point, they will be ejected.) If the truck is used to blow up the towers, the Mammoth and its factory are also blown up.
- The Scientist rescue:
  - When the nearby General is shot, the firing squad is given Hunt orders. If Allied soldiers are close enough, the squad may ignore the scientist.
  - The truck will face its back to the Scientist as it loads, like an APC. It's goofy.
  - The truck is not given the "Suicide" flag to retain orders if engaged by enemies, unlike the Spy's Mammoth. Soviet attacks can cause the truck to abort its orders, scatter from damage, and go idle.
- Sound effects:
  - Hiss sound as the gas trap is triggered.
  - Power up sound (BLEEP9) as the Tesla Coils are built.
  - Angry computer bleep (BLEEP5) when self-destruct consoles are used.
  - Scientist's "Okay" when rescued.

# Counterstrike Soviets

## Proving Grounds
See [PR 21894](https://github.com/OpenRA/OpenRA/pull/21894) and its update comments for a list.

## Soviet Soldier Volkov & Chitzkoi
- The attackers from Greece insist on running past the Soviets' armor to focus on structures. My vehicles mostly took friendly fire damage.
- Paradropped soldiers can be harmed while airborne in RA '96, and barrels in the northwest corner showcase this.
- The harvesters are triggered to self-destruct if both Refineries are destroyed. This might have to do with the next bit.
- Victory can be achieved by destroying all of Greece.
- The built Cruiser is given the "Suicide" flag, so it won't stop its orders to engage enemies. Can be thought of as Move v. Attack-Move in this case.
- Each Supply Truck holds a heal crate, while the Hospital stores a cash crate for a score bonus. (This mission swaps the wood/steel crates, which are normally cash/heal.)
- Volkov drops second from the plane, putting him in front.
- The Alloy Facility is fragile, with the same health and armor as a Camo Pillbox.
- The Barracks only produces Rifle Infantry, one at a time whenever the last dies.

# Aftermath Allies

## In the Nick of Time
- The mission can fail if all scientists die, rather than any one of them.
- Civilians galore. They do little but provide incidental vision.
- The scientists reinforce from their hiding place when the structure is attacked or infiltrated, rather than approached.
- The northern Chinook is triggered by destroying some barrels rather than hitting a footprint.
- USSR uses Allied anti-vehicle mines. These don't get tripped by moving infantry.

## Monster Tank Madness
- The V2 by the Sub Pen doesn't do much.
- Simple "Objective met" speeches for Demitri's rescue and the infiltration.
- If the Allied Barracks is destroyed (or sold), a Spy duo is reinforced with a Chinook to make the mission still doable.
- Once Demitri's hiding place is approached (`DTRI`), 2 rifle soldiers and a Heavy Tank move to guard the nearby ford at Waypoint 24.
- Once Demitri is evacuated:
  - Soviets reinforce paratroopers at Waypoint 43, near the west end of the Allies' base.
  - A flare is dropped at Waypoint 46, by the Radar Dome.
  - Greece's reinforcements are 4 Medium Tanks, 2 Artillery, and 2 Chrono Tanks. ORA gives 2 Light Tanks, 1 Medium Tank, 2 Artillery. The idle civilians from the hospital can [block them sometimes and cause oddities](https://github.com/JovialFeline/OpenRA/assets/4985264/bd2c7f34-913b-491b-8a91-115bd0f5c0fc).
  - If the Radar Dome has been or is now infiltrated, the entire map is revealed.
- The Soviets are more active, sending autocreate teams to the Allied base and at least one Demolition Truck attack against the Super Tanks (team `SOV2`).
- The area around the starting Sub Pen is revealed when the two Flame Towers are destroyed (`REV1`). This includes Waypoint 7, which shows the V2 launcher near the reveal's edge.
- After reprogramming, one of the Super Tanks "crushes" a Flame Tower at the southern base (`BOM1`).

## Negotiations
(Some other details are different so the map works smoothly in ORA. [See 20975](https://github.com/OpenRA/OpenRA/pull/20975) and its update comments.)

- Only four hostages can be escorted to safety.
- The Guide can not be escorted back to the church with the rest of the civilians. Instead, he tries to either stay by the hostage fencing or follow Tanya until the mission's end.
- Soviets can produce Tesla Tanks or Shock Troopers as soon as their War Factory is up. Service Depots or Soviet Tech Centers are not needed.
- The General's flare is not announced.
- Hostages practically hug Tanya rather than trailing ~2 cells away.
- The Soviet Chinook arrives from a random northern edge cell, so its timing will vary.

## Production Disruption
- The mission timer's start is delayed until starting paratroopers touch down. At 200 moments, its length is about 2 minutes shorter.
- The submarine's appearance is delayed because it's actually produced. Its max health is cut by half, and it guards the area for 13 moments before moving toward the exit.
- Victory conditions are a bit different (and at odds with the briefing).
  - Destroying the built submarine results in victory; the Sub Pen's destruction is not strictly needed.
  - Wiping out USSR prompts victory, so it's possible to ignore both the submarine and Sub Pen.
- Soviets LSTs reinforce immediately after the Radar Dome's capture, but their starting waypoint is several cells north.
- The Demolition Truck is noticeably weaker in '96 and using _one_ to destroy both Flame Towers doesn't seem doable. Rocket Soldiers can outrange the towers though.
- ![ProductionDisruption_HuntWalls](https://github.com/JovialFeline/OpenRA/assets/4985264/5b96a01d-bbe5-41a0-8a7d-741ae115991f)
  - All of USSR is triggered to Hunt once Greece moves within the USSR base walls, though the shifting can mess with this. This will not occur if the Forward Command is destroyed, since that already begins a fire sale.
- The bridge begins intact and is destroyed by a Soviet soldier (with a reveal) as the southern Flame Towers are revealed. ORA Demolition Trucks have a much wider range to torch the soldier, and that was probably a factor. The bridge also can not be repaired.
  - That trigger for the soldier's demolition and reveal (`BRDG`) seems bugged. Waypoint 25, the out-of-bounds submarine goal, is used for the reveal instead of Waypoint 5 at the bridge.

# Aftermath Soviets
## Shock Therapy
- When the Soviets first lose five units, another five Shock Troopers are dropped.
  - In ORA, this is swapped for a five-trooper drop that happens when both northern Pillboxes are killed, and again when both lone cabins are killed.
- Other Shock Trooper reinforcements by air are (slowly) done by Chinooks, instead of Badgers like the starting force.
- If the Radar Dome is destroyed rather than captured, a Chinook unloads Shock Troopers nearby.
- Panicky civilians keep retreating once calm. This could be mimicked with OnIdle.
- The southwest village lacks a bombing run of its own.
- Wiping out all civilians (that have reinforced so far) is required.
  - In ORA, the civilians don't have the `MustBeDestroyed` trait checked by `HasRequiredUnits()`.
  - In both, village structures don't need to be destroyed.
  - The northeast village _can_ be entirely ignored in both, but it's painful to fight Pillboxes and Artillery units with only infantry.
- A pair of infantry are reinforced at the northwest Allied base whenever their pillboxes, sandbag guards, power plant, or hospital are attacked. This repeats until either tent is destroyed/captured. (`outd`/`clr`)
  - Current Shock Therapy reinforces a larger one-time infantry force when Soviets enter the sandbagged entrance.
- Destroyers are reinforced near the southern base, 50 moments after the Missile Submarines arrive.
  - These are owned by Multi2 and their destruction is not necessary. They happen to be hostile to all other teams.
- Some "STOP THEM!" and "DESTROY THE TOWN!" text that feels redundant to me, triggered by the northern village reveal.

## Situation Critical
- Missile Submarines have noticeably less range than their ORA counterparts, which can attack the center silos.
- The delay between the bombing run and victory is much longer.
- [PR 22130](https://github.com/OpenRA/OpenRA/pull/22130) added some minor conveniences to ORA.