# Background:

An LOD (level of detail) is a concept used for many static objects in SWG. While an object _can_ be simply represented by 1 .msh (mesh) file, an LOD enables some additional features:
* The actual LOD configuration such that a lower fidelity meshes are used when the object is further away from the player
  * NOTE: While an LOD file contains the information about what mesh to use at what distance, the actual mesh data will still be stored in separate .msh files.
* Radar shape: the footprint of the object displayed on the overhead map
* Test and Write shapes: these are optional, generally simple, meshes that improve performance of the culling system used to render the world. Full disclosure, I am not familiar enough with the usage of these shapes to prescribe how you should author them, but you can import some SOE .lods to see examples. The add-on handles both importing and exporting them, even if I don't know how they're used.
* Floor file: while floors are typically used for Portalized Objects (.pob), there are cases of non-enterable buildings or city structures that need a floor, such as the Bazaar, Shuttle Ports, and the Banks in player cities. 

LODs use the `".lod` file extension and live in the `appearance/lod/` directory

An LOD may also be used as the first room in a [[POB|Portalized-Object-(POB)]] hierarchy

# How to get started:

* SWG -> LOD (Level of detail)  -> Create a basic LOD Hierarchy


# Blender Hierarchy Explained:

![Example LOD Hierarchy](https://i.imgur.com/3kvJkcg.png)

## Main LOD collection (1)
* The starting point of an LOD is a Blender Collection. The name of this collection is effectively the name of the LOD and will be used when exporting the .lod file
* Whenever you want to export your LOD, make sure you have this collection selected in the hierarchy, not any lower collection or object!
## LODs Collection (2):
* **Name is important for export. The exporter looks for the collection whose name starts with "LODs", so "LODs.001" is okay**
* A Blender Collection which represents the different fidelity meshes that comprise the LOD. 
* You should create new Blender mesh objects under this collection. These (3) are the main visual meshes for the LOD. See the [[Mesh|Static-Mesh-(MSH)]] page for more info on how to create SWG meshes in Blender.
 * Each Object needs a Float type Custom Property named "distance". The value is the distance, in meters, that this version of the mesh "pops out" (and the next mesh will be used instead). 
   * NOTE: Make sure you are creating a Custom Property on the Blender Object, not the Mesh Data: 
     * ![Distance Custom Property](https://i.imgur.com/eWSRMaO.png)
   * You can use then menu option: SWG -> LOD -> "Add 'distance' Custom Property to selected", to add the CP to all selected meshes. The default values will start at 50m, and increment by 50m per additional mesh. You can obviously change the values afterwards.
  * **The names of the objects are NOT important**. At export time, the exporter will use the root collection name, plus the 'Distance' Custom Property on each mesh object to derive the names of each child .msh (_l0, _l1, _l2, etc.)
## Hardpoints Collection (4):
* **Name is important for export. The exporter looks for the collection whose name starts with "Hardpoints", so "Hardpoints.001" is okay**
* Under the root collection is another collection, "Hardpoints". This represents the collection of hardpoints associated with the LOD. 
 * To create a hardpoint, create an "Empty Arrows" object (5) and place it where you want. The name of the empty object becomes the hardpoint name in SWG. 
 * NOTE: Blender and SWG have different coordinate systems, which is why (generally) your Mesh should face in the +Y direction in Blender in order to get it to point "forward" (+Z) in SWG. For Hardpoints in Blender, use the Blender convention (Y forward, Z Up). This will get translated to the SWG convention (Z Forward, Y Up) on export. You can use a tool like SOE Viewer, or a Debug/Optimized client, to visualize the hardpoints in-game more easily. When in doubt, import a SWG LOD and see how the hardpoints translate to Blender. 
  * ![Hardpoints Examples](https://i.imgur.com/DhFrbrD.png)

## Floor Collection (6):
* **Name is important for export. The exporter looks for the collection whose name starts with "Floor", so "Floor.001" is okay**
* There may only be one Blender Mesh object (7) under this collection, its name is NOT important. This is assumed to be the Floor Mesh
* Floor meshes are used by SWG to mark where actors can walk. They also have meta-data such as Crossable vs Uncrossable edges, edges that mark the sides of Ramps, and "nodes" used to generate Path Graphs which NPCs use to navigate. 
* See the [[Floor|Floor-(FLR)]] page for more info.

## Radar/Test/Write Collection (8):
* **Name is important for export. The exporter looks for the collection whose name starts with "Radar/Test/Write", so "Radar/Test/Write.001" is okay**
* There may be up to 3 mesh objects in this collection (9, 10, 11). The name of each informs the exporter whether its to be the Radar Shape, Test Shape, or Write Shape.
* For all 3, you do not need to UV map, nor even assign a material. Only the vertex positions and triangles are exported.
* For the Radar, the Z 'height' of the mesh is largely irrelevant since it will be projected orthographically on the overhead map. However, multiple overlapping triangles will result in darker/lighter areas of the shape on the overhead map. 

## Collision Collection (12):

* **Name is important for export. The exporter looks for the collection whose name starts with "Collision", so "Collision.001" is okay**

This collection represents the object's collision extents in SWG. Collision is used for things like line-of-sight checks on the ground, and laser collision detection in space. It is NOT the same as floors, which govern where an actor can walk. 

### Basic Collision Extents:
* A Blender Collection which represents the collision extent(s) for this LOD.
 * For SWG BoxExtents, use an Empty Box
   * Keep the Size (1,1,1) and instead use the object's scale to achieve the size you want.
 * For SWG SphereExtents, use an Empty Sphere
   * Keep the Radius 1, and instead use the object's scale to achieve the size you want. 
   * Always keep your spheres uniformly scaled. While you can skew them in Blender, SWG will not respect this.
 * For SWG CylinderExtents, create a Cylinder Mesh and ensure the name starts with "Cyln".
   * Always keep the cylinder in the default "Up" orientation. While you can rotate the cylinder in Blender, SWG only knows about vertical cylinders
   * Always keep the cylinder's verts in the default positions, instead use the object's scale to achieve the size you want. 
   * While you can non-uniformly scale the X and Y in Blender to achieve an elliptical cylinder, SWG will not respect this. 
     * You can scale the Height (Z) and radius (X and Y) independently however.
 * For SWG Mesh Extents, create a regular Blender Mesh object and ensure the name starts with "CMesh" (13).
   * Generally, any geometry is okay. It does not necessarily need to be convex or anything like that. 
   * Before exporting, make sure all Transform modifiers are applied. For instance if you moved/scaled the CMesh in Object mode, this change will not be reflected in the CMesh until you Apply Transform Modifiers
### Composite and Detail Collision Extents:
* In SWG, you can combine any/all of the above types of Extents into Composite Extents in order to achieve more complex collision (without necessarily using a Cmesh). In Blender this is automatically handled by just adding more than 1 valid object in the Collision collection.
* In SWG, a "broad-phase" collision extent can serve as a first-pass for collision detection. The broad-phase collision extents do not actually cause collision resolution, but serve to let the system know if it even needs to check against the non-broad-phase, a.k.a "fine-grained", collision extents. This is generally a simple collision extent (sphere, box) which encompasses all other collision extents.
   * In Blender, you can create a broad-phase collision extent by creating any of the valid objects in Basic Collision Extents and adding a "broadphase" Boolean type Custom Property set to True. 
   * You can create multiple broad-phase collision extents to act as a composite for the broad-phase.
     * An example of this is nebulon_frigate.lod, which has a 3-box broad-phase and then many smaller boxes + spheres as the fine grained collision.


# Import settings:

* TODO


# Output settings:

* Export Children: Whether or not to export each individual mesh object under "LODs" to a separate .msh file. This is mandatory whenever you change the actual geometry of any of the LOD meshes, but you can uncheck this to save some time when you have only modified, for example, the floor, hardpoints, or collision associated with this LOD. Otherwise, the exporter will still export the LOD meshes, even if they haven't changed.