[LAStools](https://rapidlasso.com/lastools/) is a general LiDAR data processing software. This software is capable of calculating DSM, DTM and nDSM furthermore effectively classify your point clouds into buildings, ground and vegetation points (using Axelsson algorithm). The software only partly free, most modules require licensing. 

# LAStools in practice

I recommend using LAStools from the command line. The used exe file should be moved to your working directory or you should run the program from the LAStools/bin directory and be aware of the correct usage of the absolute file paths. The software furthermore can be used under ArcGIS/QGIS but this tutorial is not covering this. It is also possible to use LAStools from own interface with starting lastoolsview.exe. Each module parametrization can always be read in more detail in the readme documents.

LAStools can also be used under Linux with [wine](https://www.winehq.org/). In that case, the commands start with wine within the shell.

## LiDAR preparation: quality check!

Normally the first steps before starting to work with a new dataset is to check the quality (georeferencing; whether the different strips fit together or not). A LAS file normally contains the attributes of the Point Source ID. If something seems to be wrong (roofs do not fit together during visualization) the data should be separated based on this attribute and the correctness of georeferencing should be checked on human-made objects. The small differences between trees in overlapping areas is a normal effect (for example because of the wind).  

![](https://github.com/eEcoLiDAR/ecolidar_knowledgebase/blob/master/Figures/Screenshot%20from%202017-09-18%2010-20-00.png)
Visualization of the georeferencing problem (source: [Pfeifer et al., 2014](http://www.sciencedirect.com/science/article/pii/S0198971513001051?via%3Dihub))

* Used LAStools module: [lasoverlap](https://rapidlasso.com/lastools/lasoverlap/): checks the overlapped areas and the differences between them

If the data quality is not satisfying and you have ground control points you can use [lascontrol](https://rapidlasso.com/lastools/lascontrol/) to correct it. If you do not have field measured ground you can use [Cloud Compare alignment and registration modules](http://www.cloudcompare.org/doc/wiki/index.php?title=Alignment_and_Registration) to define a transformation matrix and apply on the dataset. 

[LAStools quality check step-by-step tutorial](https://rapidlasso.com/2013/04/20/tutorial-quality-checking/)

## LiDAR preparation: tiling, get info about the las files!

If the dataset is too large to handle with your computer it should be tiled into rectangles before further data processing steps. 
* Used LAStools module: [lastile](https://rapidlasso.com/lastools/lastile/)

Another solution is just to filter out the area of interest. It is supported in every module within LAStools (Filter points are based on their coordinates section in README.txt files of each module).

Lastly, LAStools support to get information about your data using [lasinfo](https://rapidlasso.com/lastools/lasinfo/). Adding parametrization of -compute_density you also get information about the average point density. 

[LAStools tiling and prepares step-by-step tutorial](https://rapidlasso.com/2013/10/13/tutorial-lidar-preparation/)

## Classify your point cloud into ground, vegetation, and buildings!

* Used LAStools modules: [lasground_new](), [lasheight](), [lasclassify]()

The input is an unclassified point cloud. Firstly, you should use lasground function to classify the data into ground and non-ground points. LAStools is using [Axelsson DTM generation algorithm](http://www.isprs.org/proceedings/XXXIII/congress/part4/111_XXXIII-part4.pdf) to do that. After that, with lasheight the DTM is subtracted from the point cloud and with this, every point gets an attribute of normalized height above the ground. In the end, lasclassify module classifies the point cloud into building and vegetation.  

* An easy example script how to use it: %filename% should be replaced with your las/laz file
```
lasground_new -i %filename%.las -o %filename%_ground.las
lasheight -i %filename%_ground.las -o %filename%_ground_height.las
lasclassify -i %filename%_ground_height.las -o %filename%_ground_height_classify.las
```
## Create DSM and DTM!

* Used LAStools module: [las2dem](https://rapidlasso.com/lastools/las2dem/) 

To create a DSM you should use the highest elevation from all points falling into each grid cells. LAStools offer a -spike_free parametrization option which helps us to exclude artefacts (like points reflected from birds) during the DSM generation.

[DSM generation step-by-step manual](https://rapidlasso.com/2016/02/03/generating-spike-free-digital-surface-models-from-lidar/)

DTM should be created using only ground points. 

[DTM step-by-step manual](https://rapidlasso.com/2013/10/20/tutorial-derivative-production/)

## Derive LiDAR vegetation metrics!

* Used LAStools module: [lascanopy](https://rapidlasso.com/lastools/lascanopy/) 

LAStools is able to derive the most commonly used LiDAR metrics both within grid cells and determined objects (polygons), and many more options (circles: points with defined radius). It is working for normalized point cloud (DTM already substarcted - lasheight module). And some of the metrics is computed with a -height_cutoff parameter (points above 1.37 m is included in the calculation). All metrics can be calculated for intensity attribute.

Supported metrics: height percentiles, bincentiles, min, max, average, standard deviation, skewness, kurtosis, average square height, canopy cover and canopy density. Further option is to calculate features within defined height layers.

[Derivation of vegetation metrics step-by-step manual](https://rapidlasso.com/2017/03/27/plots-to-stands-producing-lidar-vegetation-metrics-for-imputation-calculations/)

This tool was used [Aguirre-Gutiérrez et al, 2017](http://onlinelibrary.wiley.com/doi/10.1111/geb.12622/full) and [Thers et al, 2017](http://www.sciencedirect.com/science/article/pii/S0034425717303656).