## PBRT: volume theory

Invesigate:
* https://www.pbr-book.org/3ed-2018/Volume_Scattering/Media
* https://github.com/mmp/pbrt-v3/blob/master/src/core/medium.h
* https://github.com/mmp/pbrt-v3/blob/master/src/media/grid.h

### Main processes:

**Absorption**

 *Absorption is described by the medium’s absorption cross section: probability density that light is absorbed per unit distance traveled in the medium
 * Absorption cross section may vary with both position and direction, although it is normally just a function of position. It is usually also a spectrally varying quantity.
* Total fraction of light absorbed for a ray: assume that the ray travels a distance d in direction w through the medium starting at point p

**Emission**

**In-scattering**
 * increased radiance due to scattering from other directions
 * phase functions

**Out-scattering**
 * reduces radiance along a ray due to scattering in different directions

**Attenuation or extinction**: combined effect of absorption and out-scattering

**Transmittance**: fraction of light transmitted from one point to another, accounting for absorption and out-scattering, but ignoring emission and in-scattering
 * possible to incrementally compute transmittance at multiple points along a ray
 * Negated: optical thickness. In a homogeneous medium: Beer’s law.

### Phase functions:

1D: function of angle between input and output direction - **isotropic media** (response to incident illumination is (locally) invariant under rotations)
 * reciprocal

4D: function of 2 directions - **anisotropic media** (particles arranged in a coherent structure)
 * more involved kind of reciprocity relation

**isotropic phase function**: equal scattering in all directions and is thus independent of either of the two directions

**anisotropic phase function**: biased scattering, multiple versions

**Henyey and Greenstein:** widely used phase function was developed by 

### Media:

Various representations of volumetric scattering properties in a region of space

Key operation that Medium implementations must perform is to compute the beam transmittance
 * estimate of the transmittance on the interval between the ray origin and the point at a distance of Ray::tMax from the origin

DEV:
* spatial distribution and extent of media in a scene is defined by associating Medium instances with the camera, lights, and primitives in the scene
* In pbrt, the boundary between two different types of scattering media is always represented by the surface of a GeometricPrimitive
* Intersection: returns the first intersection with a light-scattering surface along the given ray as well as the beam transmittance up to that point

Types:
* HomogeneousMedium; 
  * Henyey–Greenstein phase function (in-scattering)
  * constant absorption cross section (apsorption) and scattering coeff (out-scattering) - constant transmittance - use Beer’s law!

* 3D Grids
  * stores medium densities at a regular 3D grid of positions, similar to the way that the ImageTexture represents images with a 2D grid of samples. These samples are interpolated to compute the density at positions between the sample points.
  * constructor takes a 3D array of user-supplied density values, thus allowing a variety of sources of data (physical simulation, CT scan, etc.). Caller also supplies baseline values of apsorption cross section, scattering coeff, and phase function params to the constructor
  * Provides density(point p) function which is called by intersection/sampler. density(point p) reconstructes volume density function at point p 
    * grid samples p are assumed in [0,1]3 - The WorldToMedium transformation should be used to place the GridDensityMedium in the scene. Calculate voxel coordinates, handle out-of-array indices, interpolate density.

## Volume rendering in appleseed (https://github.com/appleseedhq/appleseed)

Investigate:

foundation/math/voxel/
 * used for constructing a voxel tree used only for fast ambient occlusion?
 * Voxel tree built only given a mesh?

foundation/math/voxelgrid.h
* used in renderer/kernel/volume
* is it used anywhere else?
* try to test it somehow.

renderer/kernel/lighting/
* Currently, only homogeneous volumes are used. Understand how is this rendered.

Bishev work on volumes:
* https://github.com/biart/appleseed-volumetric-rendering-final-report/blob/master/report.md
  * heterogenous volumes (varying density): https://www.yiningkarlli.com/projects/specdecomptracking.html
    * VDB, octree, voxels
* https://github.com/appleseedhq/appleseed/pull/2382/files
* https://github.com/appleseedhq/appleseed/pull/2391

Roadmap on volumes:
* https://github.com/appleseedhq/appleseed/projects/1

appleseed Discord on volumetrics:
* https://discordapp.com/channels/430063582777049089/430069898262216733/547582243191652353



### foundation/math/voxelgrid.h

https://github.com/appleseedhq/appleseed/blob/master/src/appleseed/foundation/math/voxelgrid.h

Contains 3D (nx x ny x nz) grid of voxels. 

Each voxel has Chanel - an array of values.

It provides direct access to voxel given voxel index in 3D grid.

It provides nearest, linear and quadratic lookup given arbitrary point expressed in the unit cube [0,1]^3. 

### renderer/kernel/volume

**volume.h/.cpp**

https://github.com/appleseedhq/appleseed/blob/master/src/appleseed/renderer/kernel/volume/volume.h

Contain voxel grid read from a file. 

1. Read a volume file header that says 3D grid dimensions (ny, ny, nz) and if voxels contain color, density, etc. channels
2. Create voxel grid with dimensions (ny, ny, nz) and each required channels for each voxel 
3. For every existing channel, read values from file to voxel grid

Can write voxel grid to a file. 

Voxel grid is represented by foundation/math/voxelgrid.h.

**occupancygrid.h/.cpp**

https://github.com/appleseedhq/appleseed/blob/master/src/appleseed/renderer/kernel/volume/occupancygrid.h

Given voxel grid containing fluid density, construct occupancy grid which tells if fluid is present at point in voxel grid.

Voxel and occupancy grid are represented via foundation/math/voxelgrid.h

### renderer/kernel/shading/fastambientocclusion.h/.cpp

https://github.com/appleseedhq/appleseed/blob/master/src/appleseed/renderer/kernel/shading/fastambientocclusion.h

Constructs AOVoxelTree and AOVoxelTreeIntersector.

AOVoxelTree:
* Every triange tessalation of each object in each assembly is added to voxel tree. Using:
  * foundation/math/voxel/voxel_builder.h 
  * foundation/math/voxel/voxel_tree.h

AOVoxelTreeIntersector: 
* Cnstructed voxel tree is intersected using:
  * foundation/math/voxel/voxel_intersector.h

Fast ambient occlusion is using constructed voxel tree. For each point on object surface, cosine-weighted hemisphere of directions is created. For each direction voxel tree is used for intersection.

### renderer/modeling

**sandbox/tests/test scenes/volume/**

https://github.com/appleseedhq/appleseed/tree/master/sandbox/tests/test%20scenes/volume

* Material with volume examples
* Currently, it seems that volumes are only homogeneous
* Volume material does not require surface shader (physical, npr or diagnostic)

**renderer/modeling/material/**

https://github.com/appleseedhq/appleseed/blob/master/src/appleseed/renderer/modeling/material/material.h

https://github.com/appleseedhq/appleseed/blob/master/src/appleseed/renderer/modeling/material/genericmaterial.cpp

One type of material is volume.

**renderer/modeling/volume/**

https://github.com/appleseedhq/appleseed/blob/master/src/appleseed/renderer/modeling/volume/volume.h

Volume provides sampling and evaluation of volume data.

https://github.com/appleseedhq/appleseed/blob/master/src/appleseed/renderer/modeling/volume/genericvolume.cpp

Current specialization is generic volume where only homogeneous volumes are supported.

It seems light transport only uses this type of volume:
* src/appleseed/renderer/kernel/lighting/materialsamplers.cpp
* src/appleseed/renderer/kernel/lighting/tracer.cpp
* src/appleseed/renderer/kernel/lighting/volumelightingintegrator.cpp
* src/appleseed/renderer/kernel/lighting/pathtracer.h

### Diagnostic surface shader

https://github.com/appleseedhq/appleseed/blob/master/src/appleseed/renderer/modeling/surfaceshader/diagnosticsurfaceshader.h

1. Frame, tile, pixel: sample renderer intersection src/appleseed/renderer/kernel/rendering/generic/genericsamplerenderer.cpp
  * here, the primary ray is constructed and the intersection is found: kernel/intersection: intersector, assemblytreeintersector, triangletreeintersector, triangle.intersect()
  * intersector and tracter are saved in shading_context
  * intersection information and ray information is saved in shadingpoint
2. Shading engine is called with shading_context and shadingpoint src/appleseed/renderer/kernel/shading/shadingengine.cpp
  * here, surface shader (physicalsurfaceshader, diagnosticsurfaceshader) and environment shader is decided
3. Diagnostic surface shader is called
  * shadingpoint and shading_context are at disposal.

For diagnosticSS figure out:
* how to construct a ray at shadingpoint in primary ray direction
* how to call intersector with this ray
* sample between first and second intersection
* use function or voxel grid (appleseed/foundation/math/voxelgrid.h) for evaluation

### API

Object, intersection, material can be defined in api: 
* https://github.com/appleseedhq/appleseed/blob/master/sandbox/examples/cpp/sphereobject/sphereobject.cpp
* Invesigate!