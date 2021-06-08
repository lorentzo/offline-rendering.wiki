## Volume rendering in appleseed (https://github.com/appleseedhq/appleseed)

### foundation/math/voxelgrid.h

https://github.com/appleseedhq/appleseed/blob/master/src/appleseed/foundation/math/voxelgrid.h

Contains 3D (nx x ny x nz) grid of voxels. 

Each voxel has Chanel - an array of values.

It provides direct access to voxel given voxel index in 3D grid.

It provides nearest, linear and quadratic lookup given arbitrary point expressed in the unit cube [0,1]^3. 

### renderer/kernel/volume

**occupancygrid.h/.cpp**

https://github.com/appleseedhq/appleseed/blob/master/src/appleseed/renderer/kernel/volume/occupancygrid.h

Given voxel grid containing fluid density, construct occupancy grid which tells if fluid is present at point in voxel grid.

Voxel and occupancy grid are represented via foundation/math/voxelgrid.h


