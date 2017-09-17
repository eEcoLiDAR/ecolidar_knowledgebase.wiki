[LAStools](https://rapidlasso.com/lastools/) is a general LiDAR data processing software. This software is capable of calculating DSM, DTM and nDSM furthermore effectively classify your point clouds into buildings, ground and vegetation points (using Axelsson algorithm). The software only partly free, most modules require licensing. 

# LAStools in practice

A lot of step-by-step tutorials are available on [rapidlasso GmbH homepage](https://rapidlasso.com/category/tutorials/). Here I just show some example codes which can be directly applied within our project. 

I recommend using LAStools from the command line. The used exe file should be moved to your working directory or you should run the program from the LAStools/bin directory and be aware of the correct usage of the absolute file paths. The software furthermore can be used under ArcGIS/QGIS but this tutorial is not covering this. It is also possible to use LAStools from own interface with starting lastoolsview.exe. Each module parametrization can always be read in more detail in the readme documents.

LAStools can also be used under Linux with using [wine](https://www.winehq.org/). In that case, the commands start with wine within the shell.

## Get meta information about your data!

## Classify your point cloud into ground, vegetation, and buildings!

```
cd C:\LAStools\bin\

set dir=G:\ALS_Workshop\TestData\
set filename=LiDAR2010_667500_517500_filt.las

lasground_new -i %dir%%filename%.las -o %dir%%filename%_ground.las
lasheight -i %dir%%filename%_ground.las -o %dir%%filename%_ground_height.las
lasclassify -i %dir%%filename%_ground_height.las -o %dir%%filename%_ground_height_classify.las
```

## Create DTM an DSM an nDSM!

## Derive canopy related features!

## Tiling your data into blocks!

## Check your data quality!