
### Cut Region
This simple effect replaces all blocks in the region with air, just like the `//cut` command.
~~~py
# [lazily] cut %worldeditregions%
cut {_region}
~~~

### Set blocks
This effect sets all the blocks in the region, just like the `//set` command.
~~~py
# [lazily] set [all] [the] blocks (of|in) [region] %worldeditregions% to %string/itemtypes/blockdatas/worldeditpattern%
set blocks in {_region} to dirt
set blocks in {_region} to sculk_catalyst[bloom=true]
set blocks in {_region} to pattern of stone, cobblestone and andesite
set blocks in {_region} to pattern from "#simplex[5][dirt,coarse_dirt,rooted_dirt]"
~~~

### Replace blocks
This effect replaces only specific blocks in the region, just like the `//replace` command.
~~~py
# [lazily] replace %string/itemtypes/blockdatas/worldeditmask% with %string/itemtypes/blockdatas/worldeditpattern% in region %worldeditregions%
# [lazily] replace %string/itemtypes/blockdatas/worldeditmask% in region %worldeditregions% with %string/itemtypes/blockdatas/worldeditpattern%
replace dirt with air in region {_region}
replace dirt in region {_region} with stone, dirt
~~~


### Set Walls or Faces
You can also set the walls or faces of a region. This will only change the outer most layer of the region, just like the `//walls` and `//faces` commands respectively.
~~~py
# [lazily] set [the] (walls|faces) of [region] %worldeditregions% to %string/itemtypes/blockdatas/worldeditpattern% [with %-worldeditmask%]
set walls of {_region} to dirt
set faces of {_region} to sculk_catalyst[bloom=true]
set walls of {_region} to pattern "#simplex[5][dirt,coarse_dirt,rooted_dirt]"
set faces of {_region} to white_concrete with mask of air
~~~

### Copy Region
Simple way to copy the area inside the region to another location instantly, just like the `//copy` and `//paste` command.
~~~py
# [lazily] copy [the] region %worldeditregions% to %locations%
copy the region {_region} to location(187,67,420):
    # (optional) whether to copy entites (false by default)
    copy entities: true
    # (optional) whether to copy biomes (false by default)
    copy biomes: false
    # (optional) a mask of blocks to only change when placing
    mask: {_mask}
    # (optional) a mask of blocks to only copy from the region
    source mask: (inverse mask of diorite)
    # (optional) rotation across the y-axis at which the build is copied
    rotation: 90
    # (optional) vector at which the copy should be scaled
    scale: vector(2,2,2)
    # (optional) vector at which the placement should be offset by
    offset: vector(0,5,0)
~~~

### Regenerate
This will regenerate the region just like the `//regen` command. Be aware that this can be quite hard on the server performance and take some time, since it's generating chunks.
~~~py 
# [lazily] regenerate [region] %worldeditregions%
regenerate {_region}:
    # (optional) seed to use. Uses the world's seed by default
    seed: 5146159088207717555
    # (optional) which biome should be generated
    biome: savanna
    # (optional) whether biomes should be included. true by default
    include biomes: true
    # (optional) a mask of blocks to only affect in the region
    mask: {_mask}
    # (optional) a mask of blocks to only generate
    source mask: (inverse mask of diorite)
~~~

### Make hollow
Hollows out the region, optionally using a specific block/pattern and thickness, alike the `//hollow` command.
~~~py
# [lazily] hollow out %worldeditregions% [(using|leaving behind) %string/itemtypes/blockdatas/worldeditpattern%] [with [a] thickness of %-integer%]
hollow out {_region}
hollow out {_region} using dirt
hollow out {_region} with thickness of 2
hollow out {_region} using stone with thickness of 3
~~~

### Set Biome
Simply sets the biome in the region, alike the `//setbiome` command.
~~~py
# [lazily] set [the] region biome of %worldeditregions% to %biome%
set region biome of {_region} to cherry grove
~~~

### Save Region
You can save a region as a structure or schematic. Read [here](https://github.com/sorya17/SkriptWorldEdit/wiki/Schematics#creating-schematics) to see how.