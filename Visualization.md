LiDAR point clouds most commonly saved into [LAS](https://www.asprs.org/committee-general/laser-las-file-format-exchange-activities.html) or more compressed [LAZ](https://rapidlasso.com/) format. That is the ASPRS standard. LAS format contained the following information: 

|  Attribute name | Description | Comment |
|  ------ | ------ | ------ |
| X |  |  |
| Y |  |  |
| Z |  |  |
| Intensity |  | Mostly uncorrected |
| Return Number |  |  |
| Number of return |  | Given pulse |
| Classification flag |  |  |
| Scanner Channel |  |  |
| Scan direction flag |  |  |
| Edge of flight line |  |  |
| Classification |  | based on ASPRS standard |
| User data |  |  |
| Scan angle |  |  |
| Point Source ID |  |  |
| GPS time |  |  |
| Red |  | RGB is coming from the fusion of simultaneously measured imagery data |
| Green |  | RGB is coming from the fusion of simultaneously measured imagery data |
| Blue |  | RGB is coming from the fusion of simultaneously measured imagery data |
| NIR |  |  |

LAS/LAZ file format is not capable of saving a large number of point cloud related attributes. 

- FugroViewer

General point cloud visualization tool, without export and edit opportunities. However capable for 2D, 3D and cross-plot visualization based on the different attributes (only las file defined attributes).

![](https://github.com/eEcoLiDAR/existed_softwaresolutions/blob/master/Figures/Screenshot%20from%202017-09-04%2014-23-28.png)

- Cloud Compare

It is capable of visualizing several numbers of defined extra attributes (from ASCII txt, csv file) and even random colorization for segmentation result visualization. In this software was implemented a large number of different LiDAR file format like pcd (PCL library), ply, obj (CAD formats), etc. 

![](https://github.com/eEcoLiDAR/existed_softwaresolutions/blob/master/Figures/Screenshot%20from%202017-09-04%2014-33-19.png)