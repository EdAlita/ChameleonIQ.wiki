# Problem Categories:
- [Error: "Cannot find sphere centers"](#error-cannot-find-sphere-centers)
- [Error: "Cannot write file, missing permission"](#error-cannot-write-file)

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

## Error: "Cannot write file"

**Symptoms:**
- On windows system know error: at the end will not save the .txt or .pdf file. But it generates all images files

**Causes:**
- You are missing the .txt at the end of the output file

**Solutions:**
- Check your command line and you must add .txt to the end of the name of the output file


**Related:** See [Configuration Guide](https://github.com/EdAlita/ChameleonIQ/wiki/Configuration)