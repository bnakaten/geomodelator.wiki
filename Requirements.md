**[Index](home)   |   [Next->](Configuration)**

_**Software: Bash, git, mamba/conda, python, Paraview**_

**1. Model details**

* Dimension: x, y and z direction (m).
* cornerPoint1: Origin coordinate (x, y, z).
* cornerPoint2: A second coordinate (x, y, z) to determine the angle in case of a spatial rotation of the model.
* Discretization:
    * discret: dx, dy and dz as numpy arrayes.
    * continues: nx, ny, nz (n ~ number of cells in direction).

**2. Lithology data (optional)**

*for 2.5D models the horizon/layer, fault/fracture point cloud can be 2D data*

* 3D horizon/layer point cloud data (csv or asc).
* 3D fault/fracture point cloud data (csv or asc).
* 3D mask point cloud data (csv or asc) or shape file to set model areas (cells) inactive is only interpreted as 2D (xy plane) data.
* [Use FreeCAD to create point data for surfaces and bild your custom static geological model](Digitalisation-and-static-model-building-in-FreeCAD)
* In some cases it is recommended to simplify point clouds of the lithology data.

![How to visualize point cloud in csv format in Paraview](uploads/9cbfebfdc965135eae0188bc70da6e44/simplescreenrecorder-2022-10-25_08.48.25.mp4 "How to visualize point cloud in csv format in Paraview"){width=400px}

![How to simplify point clouds in Paraview](uploads/7e6c50096e5cadc72dc4bf7fbcccfcb1/simplescreenrecorder-2022-10-25_09.32.59.mp4 "How to simplify point clouds in Paraview"){width=400px}


**3. python virtual environment**

Preferably use [miniforge](https://github.com/conda-forge/miniforge).

`mamba env create -f environment.yml` from [repo](https://github.com/beppobn/geomodelator).

Activate the environment `conda activate gml`

**4. Download [repo](https://github.com/beppobn/geomodelator)**

- Use git `git clone https://github.com/beppobn/geomodelator`.

**[Index](home)   |   [Next->](Configuration)**
