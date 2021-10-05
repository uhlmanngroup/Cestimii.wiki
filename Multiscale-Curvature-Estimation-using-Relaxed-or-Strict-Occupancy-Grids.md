# Multiscale Curvature Estimation using Relaxed or Strict Occupancy Grids
## Occupancy Grid Construction (if necessary)
If you have do not have a strict occupancy grid or have not constructed an occupancy grid yet, use the following code, whereby _inp_ is the input point cloud or the path to the point cloud, _rho_ is the resolution parameter (as seen above), _ocg_ specifies whether the output is supposed to be a relaxed(="rlx") or strict(="str") occupancy grid, _taulow_ is the lower-threshold parameter needed for the error minimisation when using relaxed occupancy grids, and _fill_ specifies whether the occupancy grid shall be filled or not (set this to 1 for strict occupancy grids):
```
import cestimii.occupancygrids as og
occgrid = og.constructoccgrid_pointcloud(inp, rho, ocg="str", taulow=0, fill=1)
```
If you do not have a point cloud, but a stack of images (for example .tiff or .h5py or a folder full of images), then you can use the code below to construct occupancy grids. If you have .map files in the ccp4 format, look at the [issue 3](https://github.com/uhlmanngroup/Cestimii/issues/3). For all other formats, you have to write your own occupancy grid construction method (but this is usually not difficult, feel free to message me for suggestions or help). _stacktype_ refers to the type of image stack that is put into the method (refer to documentation in source code for all possible types+indicators). The rest is similar to previously, except that the optional parameter can be used to limit the number of slices (again, see source code).
```
import cestimii.occupancygrids as og
occgrid = og.constructoccgrid_imgstack(inp, stacktype, rho=0, thr=0, ocg='str', 
                              fill=1, optional=[0,0])
```

## Principal Curvature Estimations
Now we have our occupancy grids and can use all methods that end with "_ocg". Alternatively, you can skip the first step and work with point clouds directly by using the methods that end with "_pointcloud" as these methods incorporate the occupancy grid construction stage.
In this example, we'll assume we created occupancy grids separately. The kernel radius, i.e. the scale of the multiscale curvature estimation framework is indicated by _kr_. The method below can natively work with relaxed and strict occupancy grids. If you work with point clouds directly, you have to specify the type of occupancy grid and if you want to visualise your results in napari, you should set _mask=1_, which outputs the occupancy grid as the last output. _cest_ is generally a list of five outputs (first principal curvature, second principal curvature, the first two eigenvectors of the covariance matrix (under certain conditions these are the principal directions), and the third eigenvector (which under certain conditions corresponds to the surface normals)).
```
import cestimii.curvature as cv
cest = cv.cepca_ocg(occgrid, kr)
```
## Mean and Gaussian Curvature Estimations
You can either directly output mean and Gaussian curvatures by using the methods that end with "_ocg" or "_pointcloud" or use the previously calculated principal curvatures and the methods that end with "_principalcurv".
```
mean = cv.cemean_principalcurv(cest[0],cest[1])
gauss = cv.cegauss_principalcurv(cest[0],cest[1])
```

## Visualisation in napari
This is rather straightforward. First, initialise the viewer element and then add the two (mean and Gaussian curvatures) results. 

The curvature estimation framework outputs a value for every voxel of the occupancy grid, but of course only the values on the boundary/surface are "proper" curvature estimations. You can get rid of unnecessary values by either multiplying the boundary mask (for relaxed occupancy grids, let this be a mask with 1s for all voxels over _taulow_) or occupancy grid (only if you used for strict occupancy grids!!!) to the results. 

Obviously, curvatures can also be negative. Unfortunately, if we get rid of the unnecessary estimations as above, we set them to zero. This causes suboptimal visualisation as you can try yourself. Alternatively, shift all values to the positive domain.

I like to use the "attenuated mip" visualisation, the colourmap "viridis" and hide the visualisations by default. Also, my preferred 3d interpolation type (which to this date can not be changed by a command) is "nearest", not "linear".
```
import napari
import numpy as np

viewer = napari.Viewer()
viewer.add_image((mean - np.min(mean)) * occgrid, rgb=False, colormap='viridis', rendering='attenuated_mip',
                 interpolation='nearest', attenuation=0.5, name='r=INPUTKR, mean curvature', visible=False)
viewer.add_image((gauss - np.min(gauss)) * ocg, rgb=False, colormap='viridis', rendering='attenuated_mip',
                 interpolation='nearest', attenuation=0.5, name='r=INPUTKR, Gaussian curvature', visible=False)
```

Enjoy. And if there are any questions, please message me or open an issue.