[LAStools](https://rapidlasso.com/lastools/) is a general LiDAR data processing software. This software is capable of calculating DSM, DTM and nDSM furthermore effectively classify your point clouds into buildings, ground and vegetation points (using Axelsson algorithm). The software only partly free, most modules require licensing. 

# LAStools in practice

I recommend using LAStools from the command line. The used exe file should be moved to your working directory or you should run the program from the LAStools/bin directory and be aware of the correct usage of the absolute file paths. The software furthermore can be used under ArcGIS/QGIS but this tutorial is not covering this. It is also possible to use LAStools from own interface with starting lastoolsview.exe. Each module parametrization can always be read in more detail in the readme documents.

LAStools can also be used under Linux with [wine](https://www.winehq.org/). In that case, the commands start with wine within the shell.

## LiDAR preparation (quality check, tiling, get info about the las files)

## Classify your point cloud into ground, vegetation, and buildings!

## Create DTM,DSM and nDSM!

## Derive canopy related features!

## Check your data quality!