In this section, the table summarizes the available useful packages, software solutions which can be useful during LiDAR data processing.

- General point cloud data processing

|  Software name | Ideal dataset | Download link | Functions | 
|  ------ | ------ | ------ | ------ | 
|  GRASS GIS | ALS | https://grass.osgeo.org/ |  | 
|  Cloud Compare | TLS/ALS | http://www.danielgm.net/cc/ |  |
|  LAStools (partly free) | ALS | https://rapidlasso.com/lastools/ |  |
|  OPALS (not free) | ALS/TLS | http://geo.tuwien.ac.at/opals/html/index.html |  |
|  LP360 (not free) | ALS | http://www.lp360.com/ |  |
|  TerraScan (not free) | ALS | https://www.terrasolid.com/products/terrascan_versionhistory.php |  |
|  SAGA GIS | ALS | http://www.saga-gis.org/en/index.html |  |
|  LIS (not free) | ALS/TLS | https://www.laserdata.at/ |  |
|  PCL library | TLS | http://pointclouds.org/ |  |

- Vegetation analysis

|  Software name | Ideal dataset | Download link | Functions | User guide | 
|  ------ | ------ | ------ | ------ | ------ | 
|  rLiDAR | ALS | https://cran.r-project.org/web/packages/rLiDAR/index.html |  |  |
|  lidR | ALS | https://github.com/Jean-Romain/lidR |  | https://github.com/Jean-Romain/lidR/blob/master/R/lastrees.r | 
|  itcSegment | ALS | https://cran.r-project.org/web/packages/itcSegment/index.html |  |  |
|  FUSION | ALS | http://forsys.cfr.washington.edu/fusion/fusionlatest.html |  |  |
|  Computree | TLS | http://computree.onf.fr/?lang=en |  |  |
|  3DForest | TLS | http://www.3dforest.eu/ |  |  |

- Visualization

|  Software name | Ideal dataset | Download link | Functions | User guide | 
|  ------ | ------ | ------ | ------ | ------ | 
|  FugroViewer | - | https://www.fugro.com/about-fugro/our-expertise/technology/fugroviewer |  |  |
|  Cloud Compare | ALS/TLS | http://www.danielgm.net/cc/ |  |  |
|  PCL library | TLS | http://pointclouds.org/documentation/tutorials/cloud_viewer.php |  |  |
|  potree | - | https://github.com/potree/potree |  |  |
|  plas.io | - | http://neondataskills.org/lidar-data/online-data-viewer/ |  |  |

- Data I/O

|  Software name | Licence | System | Programming language | Ideal dataset | Download link | Functions | User guide | Installation |
|  ------ | ------ | ------ | ------ | ------ | ------ | ------ | ------ | ------ |
|  PCL library | free | linux/Windows | C++/Python(partly) | TLS/low cost equipment (kinect) | http://pointclouds.org/ | pcd fileformat, kdtree/octree data handling | http://robotica.unileon.es/index.php/PhD-3D-Object-Tracking |  |
|  liblas | free | linux/windows | C++/Python (...) | - | https://www.liblas.org/ | reading las files |  |  |
|  pdal | free | linux/windows | C++ |  | https://www.pdal.io/ |  |  |  |
|  pylas | free | linux/windows | Python |  | http://pythonhosted.org/laspy/tutorial.html |  | http://pythonhosted.org/laspy/tutorial.html |  |