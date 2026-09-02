The original missions are designed with some assumptions that are no longer true in OpenRA and may need to be worked around in some way. If so, how?

## Tiberian Dawn
- Engineers could capture landed Chinooks. Should that be retained or swapped for something else, like capturing husks or freeing pilots?
  - Shows up in Cradle of My Temple (A & B), Deceit, Hostile Takeover, PSX Special Ops GDI 3, and PSX Special Ops Nod 2.
- Structures could be captured by one engineer regardless of structure health, which may be important on no-build(ish) missions. This was later changed in Red Alert to the "sabotage" style of capture.
  - Some Nod missions in ORA have key structures set to use this instant capture rule. These include the prison in `nod03a`/`nod03b`, ORCA pad in `nod07c`, and GDI "starter bases" intended to be captured in `nod08a`/`nod08b` and `nod09`.
  - From the to-do list:
    - Blindsided expects a player to capture and sell structures to build up an infantry force, earn a Chinook, and then capture a base on the other side of a river.
    - PSX Special Ops Nod M2 has a setup similar to `nod08a`/`nod08b`: regain control of a busted Nod base, sell the Construction Yard for cash, train Engineers, steal helicopters with those Engineers, and then finally capture an undefended GDI base. (Another old rule: health does not affect the sell value of structures. CustomSellValue compensates for this in `nod08a`/`nod08b`.)
- Structures could always be built next to other owned structures, including captured ones in the middle of nowhere.
  - Cradle of My Temple (A) assumes you'll build from a captured structure across the river. Blindsided is similar, where being unable to build north of the river would force the player to rely on only infantry and their first ore field. Perhaps just place a Construction Yard nearby?
- Original helicopters can only be ordered to revealed locations, and they can not reveal shroud while airborne. This is sometimes used to restrict movement (on Chinooks in particular), with flares used to uncover new areas to fly.
  - Shows up in Cradle of My Temple (A), Deceit, Hostile Takeover, and others.
  - The ORA convention (going by `gdi07` and `nod08a`/`nod08b`) is to just roll with unrestricted movement. Blindsided or Deceit may have to be adjusted for this.

## Red Alert
- More than most, Don't Drink The Water was not made for redeployable MCVs in mind. An early deploy even triggers defeat. The mission may need to handle some newly possible tactics, like an early naval backdoor or using planes to destroy Turrets west of the base before shifting.
- Like some TD missions, Caught in the Act seems designed around Chinooks not revealing or moving into shroud, though there is also a navy here.
- Certain rocky-looking tiles are no longer passable in OpenRA. Aside from Eviction Notice, this isn't very noticeable in TD. RA has new rubble tiles which were rough terrain but now block movement. They are sometimes used liberally.
  - The PR for Negotiations clears some rubble so a path can be used again. A second path is _almost_ closed off with rubble and left as-is.
  - Sarin Gas 1: Crackdown has a path into the village that is narrowed but still passable (though only at one cell). In the original mission, one of the Soviet trucks is ordered to move through a rubble field on the northwestern road.
  - Ants 1: Discovery's rubble helps close off the base along the southeast wall.
  - Missions on the to-do list:
    - Ants 2: Rescue has a rubble-covered path into the player's base, though it's not used often.
    - Brothers in Arms seems to use rubble for restricting where the player can set up or expand their base. One path near the start is covered, and two paths into a large ore field are also covered.
    - PAWN has rubble covering the main Soviet base entrance and one of the attack paths.
    - Testing Grounds spawns Chrono Tanks inside patches of rubble, near the expected location of the player's base. I'm guessing this was done so these areas could be passable but guaranteed free of structures that would block those waypoints.