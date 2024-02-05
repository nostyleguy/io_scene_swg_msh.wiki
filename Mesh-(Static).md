# Background:

A "static mesh" is the actual 3D geometry (verts, triangles, normals, UVs, etc.) used for nearly all static objects in SWG. This does not included most clothing, since it is technically animated, and thus uses an MGN.

Meshes do NOT contain the actual materials used on the object ("shader" in SWG parlance), nor their textures, but instead the mesh refers to the shader by filename, and the shaders, in turn, refer to textures by filename. 

Along with the 3D geometry data, meshes may contain hardpoints, which are basically named coordinates relative to the object, used for things like the anchor for where players' feet will snap when sitting on a piece of furniture. Hardpoints are more often stored in an LOD, but if the object uses a simple APT -> MSH filechain, they can be stored in the MSH.  

Meshes use the `".msh` file extension and live in the `appearance/mesh/` directory

# How to get started:

Just create a typical Mesh object in Blender. The name of the object will become the name of the .msh file (do not add the extension yourself).


# Blender Hierarchy Explained:

![Example Mesh with Hardpoint](https://i.imgur.com/4lTASIb.png)

## The Main object (Mesh Object):

You must use one, and only one, Blender mesh object to comprise your one SWG MSH. Some common formats (FBX) will use multiple objects in a hierarchy to comprise one object, but this is not supported by the add-on. The only exception is "hardpoints", discussed below. 
   * NOTE: You may use multiple materials on one object. These will map to multiple SPS (Shader Primitive Set) chunks in your MSH file, each using a different SWG shader. You would use typical Blender per-face material assignment to achieve this. 

## Hardpoints (Empty Arrows):
* You may create "Hardpoints" and attach them as children of the main mesh object:
   * Create an empty Arrows object in Object mode:
     * Shift+A -> Empty -> Arrows
   * Make the new Empty a child of a mesh object:
     * In Object Mode, multi-select the Arrow then the Mesh
     * Ctrl+P -> Object
   * NOTE: The name of the empty becomes the Hardpoint name, however Blender does not allow more than 1 object to have the same name in a scene, but in SWG, it is perfectly valid to have multiple same-named hardpoints (for example, guns with multiple barrels will have multiple "muzzle" hardpoints and the client will happily shoot effects out of all of them automatically). To accommodate this, the exporter will strip anything after an initial period ('.'), so 3 Empty Arrows named "muzzle", "muzzle.001" and even "muzzle.this_probably_wasn't_generated_by_blender_but_you_get_the_idea" will all export as separate hardpoints named "muzzle"

## Import settings:

* TODO


## Output settings:

* TODO

