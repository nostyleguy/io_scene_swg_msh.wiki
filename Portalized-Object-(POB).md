# Background:

A "Portalized Object" (POB) is a building or ship which avatars can walk around inside. It is comprised of rooms, a.k.a cells, and portals. Portals are the doorways (with or without a graphical door) that connect the cells. Portals can also be non-passable windows, connecting to other cells or the outside world.

POBs do NOT contain the actual mesh data for their cells, nor the data for their floors, but instead refer to them by filename. This add-on handles importing/exporting all of the necessary files from 1 hierarchy.

Each cell in a POB must contain one "Appearance" (which can be either a [[Mesh|Static-Mesh-(MSH)]] or an [[LOD|Level-of-detail-(LOD)]]), a [[Floor|Floor-(FLR)]], and references to the Portals it uses. It may also contain Collision Extents and Lights. 

POBs use the `".pob` file extension and live in the `appearance/` directory

# How to get started:

* SWG -> POB (Portalized Object) -> Create a basic POB Hierarchy

You can add a basic hierarchy for 1 room by using:
* SWG -> POB (Potalized Object) -> Add a room to the current POB Hierarchy

# Blender Hierarchy Explained:

![POB Example](https://i.imgur.com/RXDCPsA.png)

## Main POB Collection (1):

* The starting point of a POB is a Blender Collection. The name of this collection is effectively the name of the POB and will be used when exporting the .pob file
* Whenever you want to export your POB, make sure you have this collection selected in the hierarchy, not any lower collection or object!

## r0 cell (2)

Each child collection under the main POB collection represents 1 cell of the POB. Every cell is similar, but the first one, often named 'r0', is special. It represents the exterior appearance of this building/ship. It is also the only cell whose Appearance can be a full [[LOD|Level-of-detail-(LOD)]], rather than a simple [[Mesh|Static-Mesh-(MSH)]].

### Appearance (3):

* **Name is important for export. The exporter looks for either a Collection or Object whose name starts with "Appearance_". The rest of the name does not _technically_ have to match the main POB name, though it helps provide context when you have many other collections collapsed in the hierarchy view.**

* If the Appearance is a Collection, you are telling the exporter that this cells appearance should use an LOD, which allows you to add:
  * Multiple meshes for lower levels of detail
  * Hardpoints
  * Radar, Test, and Write shapes

### Collision Collection (4):

This collection represents the collision extents used for the cell. In general, this follows all the same rules as the Collision Collection in an [[LOD|Level-of-detail-(LOD)]]. Frequently, the exterior cell has a basic Mesh Extent (5). Interior cells often have no collision, but they may, which is used to block line-of-sight for things like ranged attacks. 

### Portals Collection (6):

This collection should contain links to all the Portal Objects used by this cell. Since a portal necessarily connects 2 cells, the same Portal Object should be linked to the Portals Collection in both cells. 

* To link a Portal Object to another collection, select it in the hierarchy and hit Shift + M. 

### Lights Collection (7):

This collection represents all the lights contained within the cell. This add-on uses Blender's lights to represent SWG lights, with the following mapping:

* SWG's Directional Light => Blender's Sun Light
* SWG's Ambient Light => Blender's Area Light
* SWG's Point Light => Blender's Point Light

* **NOTE: At this time, some properties stored in a SWG light can't be accurately recreated in Blender. The type, location, orientation and (diffuse) color are the only things supported right now.**

### Floor Object (8):

This mesh object represents the [[floor|Floor-(FLR)]] for the cell. 

* **Name is important for export. The exporter looks for 1 mesh whose name starts with "Floor" to identify the floor for each cell**

### Additional Cell Collections (9, 10):

Each collection immediately under the main POB collection represents a separate cell of the POB. For non-r0 (exterior) cells, the Appearance should be a simple [[mesh|Static-Mesh-(MSH)]] object. Otherwise, all its children collections (Collision, Portals, Lights) follow the rules for the r0 cell.

You can assign a more human-friendly name to the cell by renaming the cell collection from, for example, "r2" to "hallway". This will get used by the exporter to become the cell's name, which is used in things like buildouts and server-side infrastructure to refer to this cell. You do **not** need to rename all the children collections (Portals_r2, Collision_r2), or the Appearance meshes (though you might want to for your OCD). The exporter only relies on the top-level cell collection's name and infers all the lower collection relationships simply based on their existence under this collection.

# Portals:
* Portals must be separate mesh objects, linked into the Portals Collection of both rooms they are meant to link.
   * A "window" should link whatever room its in, and r0. 

* The portal mesh **must** be triangulated. The exporter does not do this automatically.

* The portal object must have no unapplied transformations (move, rotate, or scale while in Object Mode). The exporter will only use the 'local' coordinates of each vertex, so any unapplied transformations will result in undesired output.

* The portal object's name is not important, the exporter will pick them up by virtue of being in a "Portals_" collection, but the convention 'p0', 'p1', etc. makes it easier to track what you see in the .pob file. 
* Portals should face "into" whichever room they appear "first" in the overall hierarchy. So a front door in r0 should appear solid from the outside, but invisible (due to backface culling) from the inside. A doorway between two inner cells should point toward whichever cell comes "first" meaning, is higher in the hierarchy. 
  * If you ever export a POB, and the portal doesn't seem to look into the next room appropriately, you should try flipping the normals of the portal geometry and re-exporting. 

* Portals can be either passable or unpassable. Windows are an example of an unpassable portal. This is governed by a boolean Custom Property, 'passable'. If the CP is not present, the assumption is unpassable, so you want to add this to all your doorways. There is a menu option to add this to multiple portals at once:
   * SWG -> POB (Portalized Object) -> Mark selected portals as passable

* Portals may have a "door hardpoint" which is where a door appearance will be placed. Portals without this would be for the open entry to starports, player city cantinas, etc.
   * Add an "empty arrorws" object as a child to any portal mesh. One and only one hardpoint can be childed to each portal. The name of this object is irrelevant. 
   * On the empty arrows object add a string type Custom Property, "doorstyle", and assign it the .iff path of the doorstyle you want to use.

# Connecting Cells:

To ensure smooth transitions between cells, both floors of 2 adjoining cells should contain virtually the same edge (I call this the "threshold" edge). That is, the verts of both edges are in exactly the same location, even though they exist separately in both meshes. This can be tricky to accomplish. Once you have the threshold edge on one floor, you can duplicate it, separate it, join it to the _other_ cell's floor, and then fill it in with faces. 

In addition to both floors containing the same edge, the portal connecting them must go "through" the plane formed by this edge. The portal geometry can be wider/taller than the edge, but it must be on virtually the same plane. It can also be slightly underneath the edge, but not above:
![Valid Portal Placement](https://media.discordapp.net/attachments/881021263835955290/1146139273171570698/image.png?ex=65cbab60&is=65b93660&hm=7c1deb563a201d68393dc2f657e67d3350725af56b292552eb2fffb9916cd1b6&=&format=webp&quality=lossless&width=1440&height=921) 

# Import settings:
# Output settings:

* "Export Children". When true, the exporter exports all LOD/Meshes. When false, it skips over these, which can save some time if you haven't modified them. Floors and the main POB file are always exported regardless of this option
* "Use Imported Crc". If you're modifying an existing SOE POB that you imported, and it is used in a World Snapshot, you probably want to check this. SOE  used the (original) Crc to verify a POB was valid in a World Snapshot, but this meant they couldn't modify them once they were placed. They got around this by storing the Crc within the POB, and letting Maya conditionally re-write that Crc even when the POB Crc should have changed. This option does the same thing.

