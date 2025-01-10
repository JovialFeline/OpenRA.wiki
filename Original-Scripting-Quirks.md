A small batch of notes on unintuitive behavior with original TD/RA triggers and such. Nyerguds has a neat guide specifically for [TD trigger weirdness](https://steamcommunity.com/sharedfiles/filedetails/?id=2824756756).

### Bridges
In Red Alert, fully intact bridges are [swapped for the damaged alternate upon death](https://github.com/electronicarts/CnC_Remastered_Collection/blob/7d496e8a633a8bbf8a14b65f490b4d21fa32ca03/REDALERT/MAP.CPP#L1885). For this reason, bridge destruction triggers in the campaign call the "Destroy attached object" action twice.

### Cloaks and footprints
Like in Tiberian Dawn, footprint triggers are [not activated by cloaked units](https://github.com/electronicarts/CnC_Remastered_Collection/blob/7d496e8a633a8bbf8a14b65f490b4d21fa32ca03/REDALERT/FOOT.CPP#L1469-L1472).

### Destroyed
The "Destroyed by anybody" event does not strictly mean an object has been killed. An object [that is captured](https://github.com/electronicarts/CnC_Remastered_Collection/blob/7d496e8a633a8bbf8a14b65f490b4d21fa32ca03/TIBERIANDAWN/TECHNO.CPP#L2922) ([or is sold](https://github.com/electronicarts/CnC_Remastered_Collection/blob/7d496e8a633a8bbf8a14b65f490b4d21fa32ca03/REDALERT/BUILDING.CPP#L3858)) also counts as "destroyed". In Red Alert, the "Entered by" event is used to check structure captures, and new events cover infiltration or thieving. In Tiberian Dawn, there is a separate trigger for victory/defeat if an object is captured/destroyed.

### Factories
Units ordered to attack "Factories" seek structures that produce units (except Kennels), along with any Construction Yards. It's worth noting that the "No factories exist" [event in Red Alert](https://github.com/electronicarts/CnC_Remastered_Collection/blob/7d496e8a633a8bbf8a14b65f490b4d21fa32ca03/REDALERT/TEVENT.CPP#L337) does not check for structures other than (Allied/Soviet) Barracks, Airfields, War Factories, or Construction Yards.

Another quirk can come up when a bot is given control of duplicate unit producers. As an example, take a bot that owns 3 War Factories. When an autocreate team calls for 1 Heavy Tank from that bot, each factory will try to produce its own tank for the team at the same time. If the team has orders, only the first tank is recruited. Any extras can be used for future teams.

### Harvest
On rare occasions, a non-harvester is given a Harvest order. This may be a goof in some cases (like in Core of the Matter) but either way, the unit will stand still even if attacked. They do not appear to be strictly idle; they can not be recruited for teams and no idle animations are played.

Multiple civilians start with this in Lesson in Blood, and it may just be to keep them from wandering. The b-side of Allies #03 (Dead End) uses this for the firing squad at the first Soviet base. They stay frozen until their team leader is killed and they are all ordered to abandon the team and instead Hunt.

### Paradrops
Paratroopers can not be given orders. Once dropped from the plane, [any orders are scrapped](https://github.com/electronicarts/CnC_Remastered_Collection/blob/7d496e8a633a8bbf8a14b65f490b4d21fa32ca03/REDALERT/AIRCRAFT.CPP#L1474) in favor of hunting (for bot-owned units) or standing idle (for human-owned units).

Badger paradrop teams are often ordered to ["attack" a waypoint](https://github.com/electronicarts/CnC_Remastered_Collection/blob/7d496e8a633a8bbf8a14b65f490b4d21fa32ca03/REDALERT/AIRCRAFT.CPP#L1508-L1520) with their "payload", though not always. Badgers with a starting waypoint but no orders instead come from their country's edge and use the waypoint as a destination.

### Spy at Location
This order [is sometimes used to teleport](https://github.com/electronicarts/CnC_Remastered_Collection/blob/7d496e8a633a8bbf8a14b65f490b4d21fa32ca03/REDALERT/TEAM.CPP#L2789) a Chrono Tank to a waypoint, as in Negotiations or Time Flies.

### Submarine Reveals
Not a trigger exactly, but an anti-frustration feature that can affect RA '96 missions. [While a player owns nothing but submarines](https://github.com/electronicarts/CnC_Remastered_Collection/blob/7d496e8a633a8bbf8a14b65f490b4d21fa32ca03/REDALERT/HOUSE.CPP#L1156-L1160), those submarines will be forced to the surface. If you have wondered why, for example, Turkey has a random out-of-bounds Destroyer in Siberian Conflict 2: Trapped, this is the reason.