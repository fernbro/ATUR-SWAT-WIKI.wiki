Setting up the SWAT+ model for an area requires many input datasets. For the ATUR project, the following steps were all completed in the QSWAT GUI (ver. x) in QGIS (ver. y). Any optional inputs and parameters not specified in the steps below were left as their defaults.

## **Full model input list: (use is broken down below)**

**Spatial data:**
1. Shuttle Radar Topography Mission (SRTM) digital elevation model (DEM) (https://doi.org/10.5066/F7PR7TFT)
     - 30 meters
2. SSURGO and STATSGO soil map (gNATSGO Arizona geodatabase, October 2023 (https://nrcs.app.box.com/v/soils)) and properties (SWAT+ provided database) 
     - 10 meters
3. DSOL soil map and properties (https://doi.org/10.1016/j.catena.2023.107339) for Mexico and unsurveyed US areas 
     - 250 meters
4. North American Land Change Monitoring System land cover (2020)
     - 30 meters
     - https://www.mrlc.gov/data/north-american-land-change-monitoring-system

All data were reprojected to EPSG:32612 (UTM Zone 12N Projected CS)

**Forcing data:**

Values come at a 4 km resolution, but were averaged across the subbasins (approximately HUC12 scale; delineation described below) as SWAT+ uses one weather station per subbasin.

1. PRISM daily precipitation and maximum & minimum temperature 
2. For Mexico subbasins, CONUS-404 daily precipitation and maximum & minimum temperature 

The rest of the forcing inputs (relative humidity, wind speed and direction, and incoming solar radiation) were taken from the SWAT+ random weather generators, with their distributions all based on >30 years of data.

## **Model setup steps with detailed inputs:**

### 1. Watershed Delineation: uses a digital elevation model, TauDEM, and user specifications to create subbasins and channel networks.

**Inputs:**
* SRTM DEM

**User parameters:**
* **Stream threshold:** the area draining into a cell that defines the start of a _stream_
     - set to 50 square kilometers
* **Channel threshold:** area draining into a cell that defines the start of a _channel_
     - set to 5 square kilometers. Channel and stream processes are modeled slightly differently, but this threshold is flexible.
* **Merge threshold:** used to merge small subbasins below this size with nearby subbasins.
     - set to 5% of average subbasin area.
* **Create landscapes:** creates floodplain areas, important for groundwater exchange if the _gwflow_ module is in use.  
     - designated as an area two times the channel width (calculated with full-basin parameters using an equation described in the QSWAT documentation) as a _channel buffer_

### 2. Creating HRUs: uses soil and landcover inputs and user specifications to parameterize _hydrological response units_ (HRUs), the spatial objects for which model outputs are calculated.

**Inputs:**
* NATSGO or NATSGO + DSOL soils
* NALCMS land cover

Each of these inputs requires a lookup table, which translates the thematic maps to SWAT-recognized soil and land cover types. This is how parameters are associated with particular HRUs. Lookup table documentation WIP.

**User parameters:**

HRUs are created from discrete spatial combinations of land cover, soil type, and slope.

* **Slope bands:** the provided values delineate slope values that will separate HRUs, allowing for flexible complexity in hillslope processes. For DEM cells with slope values within a slope band, these cells will be grouped together for the purposes of creating spatial objects in the model.
     - set to 0% and 15% (HRUs will _not_ contain cells with slope values both above and below 15%)
* **Delineation thresholds**: to reduce the number of HRUs (create a coarser representation of the landscape), spatial objects can be filtered  out and combined with others.
     - set to filter by percentage of landscape unit
     - filters used were 20% for land use, soil, and slope
     - the wooded wetland (wewo) land use type was exempt from the filter
