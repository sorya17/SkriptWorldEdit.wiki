# Creating schematics
You can save a [region](Creating-Regions) as a schematic or structure under either a path or name, which will use the default schematics directory (usually under `plugins/FastAsyncWorldEdit/schematics/`) if only the name is provided. You can use the effect below to do so:
~~~py
# save %worldeditregions% as [a] (:schematic|structure) (:named|with path) %string%
save {_region} as a schematic named "example"
save {_region} as a schematic with path "./mySchematics/example.schem"
save {_region} as a structure with path "./mySchematics/structure.nbt"
~~~
or by using the section, which gives you many more configurable options:
~~~py
# save %worldeditregions% as [a] (:schematic|structure) (:named|with path) %string%
save {_region} as a schematic named "example":
    # whether to save entites (false by default)
    include entities: true
    # whether to save biomes (false by default)
    include biomes: true
    # whether to overwrite any existing schematic with this path/name (true by default)
    overwrite existing: false
    # optional location that this schematic will paste around
    origin: location(1,2,3)
    # a optional mask of blocks to ignore and not save to the file
    mask: dirt, stone, air
~~~


# Pasting schematics
You can paste a schematic by it's name or full path. You can use the effect below to do so:
~~~py
# paste [the] schematic (:named|with path) %string% at %locations%
paste schematic named "example" at {_loc}
paste schematic with path "./mySchematics/example.schem" at {_loc}
~~~
or by using the section, which gives you many more configurable options:
~~~py
# paste [the] schematic (:named|with path) %string% at %locations%
paste schematic named "example" at {_loc}:
    # whether to paste entities (false by default)
    paste entities: true
    # whether to paste biomes (false by default)
    paste biomes: false
    # whether to ignore air (false by default)
    ignore air: true
    # a optional mask of blocks to ignore from the schematic
    mask: {_mask}
    # optional rotation across the y-axis at which the schematic should be placed
    rotation: 90
    # optional scale at which the schematic should be placed
    scale: vector(2,2,2)
    # optional vector letting you offset the schematic placement from it's center
    offset: vector(0,5,0)
~~~


# Loading schematics
Loads a schematic and keeps it cached. When you paste the schematic later, it will not have to load it again. This can be useful if you paste a schematic frequently, but should be used with care.
~~~py
# (load|cache) [the] schematic (:named|with path) %string%
load schematic named "example"
load schematic with path "./mySchematics/example.schem"
~~~
Of course, you can also unload a schematic:
~~~py
# unload [the] schematic (:named|with path) %string%
# unload all [of] [the] [loaded|cached] schematics
unload schematic named "example"
unload schematic with path "./mySchematics/example.schem"
unload all schematics
~~~
And to check which schematics are currently loaded:
~~~py
# [all] [of] [the] (loaded|cached) schematics
broadcast all loaded schematics
~~~