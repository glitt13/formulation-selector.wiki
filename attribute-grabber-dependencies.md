## hydrofabric

Core to the attribute grabber is the [NOAA-OWP/hydrofabric](https://github.com/NOAA-OWP/hydrofabric).

If creating a conda environment, the following steps appropriately configure the environment for the hydrofabric:

```
conda install rust
conda install gdal
conda install -c conda-forge udunits2
conda install -c conda-forge libnetcdf
conda install -c conda-forge libsodium
conda install -c conda-forge r-arrow # importantly allows s3 compatibility!! 
conda install -c conda-forge r-terra
conda install -c conda-forge r-sf
remotes::install_github("mikejohnson51/AOI")
remotes::install_github("mikejohnson51/climateR”)
remotes::install_github("NOAA-OWP/hydrofabric")
```

Note that the arrow package needs `arrow::arrow_with_s3() == TRUE`. If `FALSE`, and not installing from conda-forge, consider downloading arrow via [apache's r-universe](https://apache.r-universe.dev/arrow).