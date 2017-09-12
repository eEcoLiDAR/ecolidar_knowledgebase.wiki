[OPALS (Orientation and Processing of Airborne Laser Scanning Data)](http://geo.tuwien.ac.at/opals/html/index.html) is a modular based C++ software for general point cloud processing. OPALS data manager is capable of processing national-wide datasets save point cloud related metrics along with the cell, raster based approaches. This software tool to handling both raster and vector data representations. Currently, it is capable of calculating LiDAR derivatives however not included segmentation or classification (currently that is the main developing direction) and visualization modules. After the data processing, you can handle your data in a selected GIS software or Python for further analysis.

In the case, of OPALS is not free to use (just under 1 million points) and it has a well-documented manual I will just highlight the modules which can be interesting for our project and summarize what kind of features can be derived using OPALS. OPALS can be used both from the command line (batch) (similar to LAStools) or from Python. 

# Main functions

## LiDAR preprocessing:

* [Full waveform decomposition](http://geo.tuwien.ac.at/opals/html/ModuleFullwave.html) directly from raw measured data

* [Direct and relative georeferencing](http://geo.tuwien.ac.at/opals/html/pkg_opalsGeoref.html) (global optimization with least squares method for determining the transformation matrix) and data quality report

* [Radiometric calibration](http://geo.tuwien.ac.at/opals/html/ModuleRadioCal.html)

* Tiling, cutting, filtering

* [Ground and non-ground classification](http://geo.tuwien.ac.at/opals/html/ModuleRobFilter.html) 

## Feature Calculation possibilities

– Point cloud based ([Normal vector + eigenvalues calculation](http://geo.tuwien.ac.at/opals/html/ModuleNormals.html), [EchoRatio](http://geo.tuwien.ac.at/opals/html/ModuleEchoRatio.html), [Point Statistics](http://geo.tuwien.ac.at/opals/html/ModulePointStats.html) in based on different criteria (sphere, cylinder, etc.)) + [module](http://geo.tuwien.ac.at/opals/html/ModuleAddInfo.html) which able to handle user defined calculations

– [Cell based](http://geo.tuwien.ac.at/opals/html/ModuleCell.html) (statistical descriptor within cells)

– [Interpolation based](http://geo.tuwien.ac.at/opals/html/ModuleGrid.html) (gridding and grid related features like slope, aspect, sigma)

– Basic imagery processing opportunities (edge detection, morphological, smoothing, openness, user defined calculations, masking)

## Small OPALS practical exercises

Calculate point cloud related features! (using opalsNomals, opalsEchoRatio, opalsPointStats, opalsAddInfo)

Calculate cells based features! (opalsCell)

Derive DTM and slope, aspect, openness related to the DTM, DSM, nDSM  and slope, aspect, oppenness related to the DTM! (opalsRobFilter, opalsGrid,opalsAlgebra)

Data quality and georeferencing task (opalsQuality and opalsGeoref via python)
Radiomeric calibration (opalsRadioCal)