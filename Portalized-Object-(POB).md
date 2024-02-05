# Background:

A "Portalized Object" (POB) is a building or ship which avatars can walk around inside. It is comprised of rooms, a.k.a cells, and portals. Portals are the doorways (with or without a graphical door) that connect the cells. Portals can also be non-passable windows, connecting to other cells or the outside world.

POBs do NOT contain the actual mesh data for their cells, nor the data for their floors, but instead refer to them by filename. This add-on handles importing/exporting all of the necessary files from 1 hierarchy.

Each cell in a POB must contain one "Appearance" (which can be either a [[Mesh|Static-Mesh-(MSH)]] or an [[LOD|Level-of-detail-(LOD)]]), a [[Floor|Floor-(FLR)]], and references to the Portals it uses. It may also contain Collision Extents and Lights. 

Meshes use the `".pob` file extension and live in the `appearance/` directory

# How to get started:

* SWG -> POB (Portalized Object)  -> Create a basic POB Hierarchy

# Blender Hierarchy Explained:

![POB Example](https://i.imgur.com/RXDCPsA.png)


## Import settings:

* TODO


## Output settings:

* TODO

