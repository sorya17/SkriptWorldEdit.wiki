## What is a Region?
Regions are one of the core concepts in WorldEdit. A region represents a 3D shape in the world and defines the area that WorldEdit operations will affect. SkriptWorldEdit currently supports four region types: cuboid, cylinder, ellipsoid, and convex polyhedral. All these region types are explained below.


### Cuboid Region
The simplest and most commonly used region type. A cuboid region represents a rectangular 3D area defined by two locations in the world.
~~~py
# [a] [new] [cuboid] region (between|within|from) %location% (and|to) %location%
set {_region} to region between {_loc1} and {_loc2}
~~~
### Cylindrical Region
A region shaped like a cylinder, defined by a center location, width, length, and a height.
~~~py
# [a] [new] cyl[ind(er|rical)] region (from|at) %location% with radi(i|us) %numbers% and height %integer%
# [a] [new] cyl[ind(er|rical)] region (from|at) %location% with size %vector%
set {_region} to cylindrical region at {_loc} with radius 7 and height 1
set {_region} to cylindrical region at {_loc} with radii (4,7) and height 2
set {_region} to cylindrical region at {_loc} with size vector(5,3,7)
~~~
### Ellipsoid Region
A region shaped like an ellipsoid (oval sphere), defined by a center location and radii along each axis. This allows you to create rounded or stretched spherical regions of varying sizes.
~~~py
# [a] [new] spher(e|ical) region (from|at) %location% with radius %number%
# [a] [new] ellips(e|oid) region (from|at) %location% with width %number%[(,| and) length %-number% and height %-number%]
# [a] [new] ellips(e|oid) region (from|at) %location% with size %vector%
set {_region} to a spherical region at {_loc} with radius 5
set {_region} to a ellipsoid region at {_loc} with width 5, length 2 and height 3
set {_region} to a ellipsoid region at {_loc} with size vector(5, 3, 2)
~~~
### Convex Polyhedral Region
A more advanced region type defined by a collection of vertices (locations). Each location represents a corner of the shape, allowing you to create more complex regions than basic geometric shapes. Additional vertices can also be added after the region has been created.
~~~py
# [a] [new] convex poly[hedral] region (from|with|using) [vertices] %locations%
set {_region} to convex polyhedral region using {_locations::*}
add {_location} to {_region}
~~~