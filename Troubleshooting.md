# Problem Categories:
- [Error: "Cannot find sphere centers"](#error-cannot-find-sphere-centers)


## Error: "Cannot find sphere centers"

**Symptoms:**
- ROI optimization fails
- ROIs location is weird
- Center are not correct
- Missing output plots

**Causes:**
- Wrong CENTRAL_SLICE
- Incorrect voxel spacing
- Image orientation issues ORIENTATION_YX

**Solutions:**
1. Check central slice with viewer
2. Verify SPACING in config
3. Play around changing Sings in ORIENTATION_YX
4. Also you can use the chameleoniq_cord playing around with the sing for the orientation to obtain the correct vox in python.

**Related:** See [Configuration Guide](https://github.com/EdAlita/ChameleonIQ/wiki/Configuration)