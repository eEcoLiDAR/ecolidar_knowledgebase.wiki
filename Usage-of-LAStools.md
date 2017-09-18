[LAStools](https://rapidlasso.com/lastools/) is a general LiDAR data processing software. This software is capable of calculating DSM, DTM and nDSM furthermore effectively classify your point clouds into buildings, ground and vegetation points (using Axelsson algorithm). The software only partly free, most modules require licensing. 

# LAStools in practice

I recommend using LAStools from the command line. The used exe file should be moved to your working directory or you should run the program from the LAStools/bin directory and be aware of the correct usage of the absolute file paths. The software furthermore can be used under ArcGIS/QGIS but this tutorial is not covering this. It is also possible to use LAStools from own interface with starting lastoolsview.exe. Each module parametrization can always be read in more detail in the readme documents.

LAStools can also be used under Linux with [wine](https://www.winehq.org/). In that case, the commands start with wine within the shell.

## LiDAR preparation: quality check!

Normally the first steps before start working with a new dataset check the quality (georeferencing errors, the different strips fit together or not). LAS file normally is containing the attributes of Point Source ID if something seems to be wrong (roofs are not fit together during visualization) the data should be separated based on this attribute and check the quality of the data. 

![](https://github.com/eEcoLiDAR/ecolidar_knowledgebase/blob/master/Figures/Screenshot%20from%202017-09-18%2010-20-00.png)
Visualization of the georeferencing problem (source: [Pfeifer et al., 2014](http://www.sciencedirect.com/science/article/pii/S0198971513001051?via%3Dihub))

LAStools modules:
*[lasoverlap](https://rapidlasso.com/lastools/lasoverlap/): checks the overlapped areas and the differences between them

[LAStools quality check step-by-step tutorial](https://rapidlasso.com/2013/04/20/tutorial-quality-checking/)

If the data quality is not satisfied and you have ground control points you can use [lascontrol](https://rapidlasso.com/lastools/lascontrol/) to correct it. If you do not have field measured ground you can use [Cloud Compare alignment and registration modules](http://www.cloudcompare.org/doc/wiki/index.php?title=Alignment_and_Registration) to define a transformation matrix and applied on the dataset. 

## LiDAR preparation: tiling, get info about the las files!

If the data is too large to handle with your computer should be tiled before further data processing step. 

Another solution just filters out the area of interest (within defined polygon etc.) it is supported in every module within LAStools.

Step-by-step tutorial about how to check the LiDAR data quality is available  

## Classify your point cloud into ground, vegetation, and buildings!

## Create DTM,DSM and nDSM!

## Derive canopy related features!