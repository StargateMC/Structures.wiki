Tags for spawning:

### Spawning Criteria

* The **developmentStage** tag specifies how advanced this structure is. 0 constitutes primitive, 7 constitutes the structure being of ancient level tech/design.

This will restrict the structure to only spawn on worlds with a native faction that is of the above development level.
If this tag is missing, it will spawn regardless of a worlds' development level.

* The **races** tag specifies what races this structure can spawn for. This means that if a structure is spawned on a world with a native faction, it will only be maintained/undamaged/populated by npcs if it matches the above world's race.

If this tag is not set, the structure will spawn for all races.

### Npcs

* The **npcSpawns** tag on a block will cause It to be replaced by an npc.


### Factions

### Special block handling

Some blocks require special handling to be placed correctly during generation.

A great example of this is stargates, DHDs or ZPM holders.

* The **zpm** tag should be placed directly above any ZPM Console, ZPM Interface Cart or ZPM Hub.

This will do conditional handling around how often the block should spawn, as well as if it should contain a ZPM.
It also handles what capacity remains on the ZPM.

* The **sgbase** tag should be placed directly above any stargate base block, regardless of orientation.

This will allow the stargate to generate, merge and link to any nearby DHD properly.

* The **dhd** tag should be placed directly above any DHD block.

This will do conditional handling around how often the block should spawn, as well as link it to any stargate the spawned nearby. It will also placed a random amount of naquadah in the inventory on occasion.

* chance
* npcSpawns
* biomes
* createsFaction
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