[OPALS (Orientation and Processing of Airborne Laser Scanning Data)](http://geo.tuwien.ac.at/opals/html/index.html) is a modular based C++ software for general point cloud processing. OPALS data manager is capable of processing national-wide datasets save point cloud related metrics along with the cell, raster based approaches. This software tool to handling both raster and vector data representations. Currently, it is capable of calculating LiDAR derivatives however not included segmentation or classification (currently that is the main developing direction) and visualization modules. After the data processing, you can handle your data in a selected GIS software or Python for further analysis.

In the case, of OPALS is not free to use (just under 1 million points) and it has a well-documented manual I will just highlight the modules which can be interesting for our project and summarize what kind of features can be derived using OPALS. OPALS can be used both from the command line (batch) (similar to LAStools) or from Python. 

# Main functions

## LiDAR preprocessing:

* Full waveform decomposition directly from raw measured data

* Direct and relative georeferencing (global optimization with least squares method for determining the transformation matrix) and data quality report

* Radiometric calibration

* Tiling, cutting, filtering

* Ground and non-ground classification 

## Feature Calculation possibilities

– Point cloud based (Normal vector + eigenvalues calculation, EchoRatio, Point Statistics in based on different criteria (sphere, cylinder, etc.)) + module which able to handle user defined calculations

– Cell based (statistical descriptor within cells)

– Interpolation based (gridding and grid related features like slope, aspect, sigma)

– Basic imagery processing opportunities (edge detection, morphological, smoothing, openness, user defined calculations, masking)

## Small OPALS practical exercises

Calculate point cloud related features! (using opalsNomals, opalsEchoRatio, opalsPointStats, opalsAddInfo)

Calculate cells based features! (opalsCell)

Derive DTM and slope, aspect, oppenness related to the DTM, DSM, nDSM  and slope, aspect, oppenness related to the DTM! (opalsRobFilter, opalsGrid,opalsAlgebra)

Data quality and georeferncing task (opalsQuality and opalsGeoref via python)
Radiomeric calibration (opalsRadioCal)