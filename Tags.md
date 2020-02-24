Tags for spawning:

### Spawning Criteria
* **races**
### Structure Ownership

### Factions

### Special block handling

### Conditional block handling

Some blocks require special handling to be placed correctly during generation.

A great example of this is stargates, DHDs or ZPM holders.

* The **zpm** tag should be placed directly above any ZPM Console, ZPM Interface Cart or ZPM Hub.

This will do conditional handling around how often the block should spawn, as well as if it should contain a ZPM.
It also handles what capacity remains on the ZPM.

* The **sgbase** tag should be placed directly above any stargate base block, regardless of orientation.

This will allow the stargate to generate, merge and link to any nearby DHD properly.

* The **dhd** tag should be placed directly above any DHD block.

This will do conditional handling around how often the block should spawn, as well as link it to any stargate the spawned nearby. It will also placed a random amount of naquadah in the inventory on occasion.

* races
* chance
* npcSpawns
* biomes
* developmentStage
* createsFaction
* sgbase
* requiresHabitableZone
* requiresNearStar
* requiresFarFromStar
* requiresFaction
* requiresAtmosphere
* spawnsInAir
* spawnsOnLava
* spawnsOnWater
* spawnsUnderWater
* spawnsUnderLava
* spawnsInLava
* spawnsInWater
* spawnsNearSurfaceSolid
* spawnsUnderground
* requiresPlanet
* requiresMoon
* requiresRings
* requiresNoRings
* requiresNoAtmosphere
* requiresNoFaction
* zpm