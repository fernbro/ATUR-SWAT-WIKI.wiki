Setting up the SWAT+ model for an area requires many input datasets. For the ATUR project, the following steps were all completed in the QSWAT GUI (ver. x) in QGIS (ver. y). 

1. Watershed Delineation: uses a digital elevation model, TauDEM, and user-specified parameters to create subbasins and channel networks.
** Inputs: **
* Shuttle Radar Topography Mission (SRTM) Digital elevation model
> * 30 m resolution
* Stream threshold: the area draining into a cell that defines the start of a _stream_
> * set to 50 square kilometers
* Channel threshold: area draining into a cell that defines the start of a _channel_
> * set to 5 square kilometers
> Channel and stream processes are modeled slightly differently, but this threshold is flexible.
