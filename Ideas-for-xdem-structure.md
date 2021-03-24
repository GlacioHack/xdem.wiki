# coreg.py

Each coregistration function should have the following attributes (names to be discussed):
- fit: calculates the transformation between a reference DEM and a source DEM (inputs: dem_ref, dem_tba, kwargs - Outputs: save result as transformation matrix + optional ramp)
- transform_matrix: the calculated transformation matrix (except for deg >1 deramping)
- apply_to_dem: apply the previously calculated transformation to a given DEM (input: dem_tba - output: coregistered DEM)
- apply_to_points: apply the transformation to a point/camera, i.e. X/Y/Z and possibly orientation (input: camera position/rotation=array of size 3 or 12 - output: transformed camera)

Ideally, the coregistration methods should have a method to chain/add them. Below is an example of a typical use case:
```
# Calculate a horizontal shift
coreg_nk = xdem.coreg.Coregistration("nuth_kaab")
coreg_nk.fit(dem_ref, dem_tba)
dem_coreg = coreg_nk.applyt_to_dem(dem_tba)

# Remove a tilt
coreg_ramp = xdem.coreg.Coregistration("deramping")
coreg_ramp.fit(dem_ref, dem_coreg)

# Sum up the two transformations
coreg_final = coreg_nk + coreg_ramp

# Apply transformation to all similar DEMs
for dem in list_dems:
    dem_coreg = coreg_final.apply_to_dem(dem)

# Apply transformation to a camera
camera = (X, Y, Z)
camera_coreg = coreg_final.apply_to_points(camera)
```