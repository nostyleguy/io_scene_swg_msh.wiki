# Background:

A floor is a 3D mesh which represents where avatars can walk within a structure. Floors are used for both [[POBs|Portalized-Object-(POB)]] and [[LODs|Level-of-detail-(LOD)]]. An example of an LOD with a floor is a municipal bazaar which does not have an interior, but allows avatars to walk on them in certain spots but not others.

Floors use the `".flr"` file extension and live in the `appearance/collision/` directory

# How to get started:

A floor can not exist by itself. It is always within the hierarchy of either an LOD or a POB. Editing the floor of an LOD in isolation is theoretically possible, but editing the floor of a POB cell is not logically valid because the POB's portals need to be considered in order for the floor to generate with the correct data about which triangles touch which portals.

Thus, you will get started by creating an LOD or POB, and then creating the floor object within those hierarchies. In either case, the floor is a basic mesh object. You can create it initially by selecting the faces of your visual mesh which represent the floor, duplicating them, and separating the selection into a new object. Depending on whether you're working with an LOD or POB, you must follow the following conventions:

* LOD: The floor of an LOD must be in a child collection whose name starts with "Floor_". The name of the floor mesh is irrelevant
* POB: The floor of a POB cell must be linked into the main collection for the cell. The name of the floor mesh must start with "Floor_" (1)

# Blender Hierarchy Explained:

![Floor Example](https://i.imgur.com/djPYK7K.png)

## The Floor (1):

You must use one, and only one, Blender mesh object to represent your floor. You do not need to UV map or assign any materials. The triangles of the mesh become the triangles of the floor in SWG. 

* **NOTE** The floor mesh **must** be triangulated. The exporter does not do this automatically, since it will generate new edges that you might want to mark a particular way, so you must always triangulate your mesh before export. 

* **NOTE** It is also critical that your floor object has no unapplied transformations (move, rotate, or scale while in Object Mode). The exporter will only use the 'local' coordinates of each vertex, so any unapplied transformations will result in undesired output.

### Edge Types:

Each edge of a floor has a type (Crossable, Uncrossable, Ramp Edge). In Blender, I use some existing edge-related features to accommodating marking these:
* Uncrossable (3): Mark Seam (edge will be colored red in edit mode)
* Ramp Edge (4): Mark Sharp (edge will be colored teal in edit mode)
* Crossable: No markings

The purpose of an Uncrossable edge is to mark an edge that an avatar can not cross. These will generally be around the perimeter of the floor, but not necessarily. Any perimeter edge you want an avatar to be able to cross to get onto your floor (from the outside world, or another cell's floor) should remain crossable.

The purpose of a Ramp Edge is to mark an edge which might be underneath the terrain, and also directly under a crossable edge of the floor you want an avatar to be able to enter onto. Most player houses have large subterranean ramps to accommodate the variance in SWG terrain, and use Ramp Edges to allow the player to be able to enter straight onto the 'porch' without using the actual ramp. 

### Fallthrough Triangles (6):

Some of the triangles of a floor can be logically grouped into the "fallthrough" group. This allows the terrain to take priority for collision first, until you reach parts of the exterior collision that are above the ground, such as a porch or step. Without this concept, you would be bound to the triangle geometry as soon as you were over it.

In Blender, I use the "Face Maps" feature to implement this. A Face Map is just a logical group of faces, similar to a Vertex Group for vertices.
* To create a fallthrough group, just add a Face Map to your Floor mesh named "fallthrough"(5) and assign the relevant triangles to it (6). 
* **NOTE**: Face Maps were removed from Blender in 4.0. As a result, this add-on is NOT compatible with any version high than that. 

## CellWaypoint (2):

Floors also contain the "Path Graph" used by the game's NPCs to navigate around a structure. A Path Graph is a collection of nodes and edges connecting them. These provide a macro level of navigation around the floor. 

As a designer, you must add "Cell Waypoint" nodes to your floor to give NPCs an idea of what areas they can reach. Without them, an NPC will not know it can walk anywhere on your floor. You do this by adding objects as children to your floor, and naming them something that starts with "CellWaypoint". Some guidance about placing these:
* The actual type of object used for the CellWaypoint is irrelevant. The importer will use a basic sphere mesh, but it could be an empty arrows, or a Cube mesh, or anything. 
* **Important:** your CellWaypoint object needs a float type Custom Property named 'radius'. Theoretically, the radius value can influence how SWG uses certain nodes in the PathGraph, but as far as I have seen, the value is always 1 for every flr in the game. I'll probably remove this requirement at some point, but for now, the exporter will fail without it. 
* You should have at least one CellWaypoint per POB cell. More will give even better navigation within your cell.
* The height (Z position) of the nodes is important. It should be on the plane of the triangle, not above or below. This can be hard on any non-level triangle, so avoid placing CellWaypoints on such triangles. 
* If your floor has any concave parts, you want to set up the CellWaypoints such that connecting them would give NPCs a logical path around your cell without crossing any uncrossable edge or empty space. 
   * You do not manually connect the nodes to each other, instead, an algorithm is ran at export to connect them in a way that takes into account edge cross-ability. 
* You can see a preview of what nodes will be connected by using the SWG -> FLR (Floor) -> Visualize Pathgraph menu option with the Floor object selected. This function creates a new Collection, outside your main LOD/POB, with copies of all the CellWaypoints, and lines connecting them the same way the export will.
   * The objects used in the visualization are not logically related to your LOD/POB hierarchy in any way. Moving the duplicate nodes or edges will not influence the Path Graph. You need to move the real nodes on your floor and re-run the visualization option to see a change.
   * The objects used in the visualization are harmless, but might clutter your scene. You can destroy them whenever you like 






