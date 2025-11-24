**[<-Previous](Requirements)   |   [Index](home)   |   [Next->](Generate-model)**

**Program**

Create a copy of a preferred example directory with a project name of choice and delete files in sub directory input.

```
cd geomodelator
cp -r examples/.... examples/project1
cd examples/project1
```

**Model**

Adapted the configuration file `configuration`.

1. Main path and format details:

```
config:
  file: configuration.yaml         # name of this file
  base: examples/2d                # project directory path
  inputPath: input                 # path to csv/asc files
  csv:
    columns:                       # order of csv/asc coordinate columns
    - x                         
    - y
    - z
    compress: true                 # output as zip file
    delimiter: ,                   # csv/asc value delimiter
    header: 1                      # number of csv/asc file header lines
  outputPath: output               # path to output files
  shapePath: input/shape           # path to shape files
  modelFileVtk: model.vts          # name of output model file
```
   
2. Model details:

```
model:
  3d: true                         # model type: if 3d set to true or 2d+ set to false                     
  cornerPoint1:                    # front bottom left model corner coordinates
  - 0
  - 0
  - 0
  cornerPoint2:                    # front bottom right model corner coordinates (for processing of rotated models)
  - 5
  - 0
  - 0
  dimension:                       # model length in x,y,z direction in meter
  - 5
  - 10
  - 10
  discretisationType: n            # *n* for continues and *d* for discrete discretisation
  # *cellNumber...* only handled if *discretisationType* = n
  # number of cells in x direction (model length in x direction is splitted into 
  # *cellNumberX* equal cells regarding length)
  cellNumberX: 10                   
  # number of cells in y direction (model length in y direction is splited into 
  # *cellNumberY* equal cells regarding length)
  cellNumberY: 20       
  # number of cells in z direction (model length in z direction is splitted into 
  # *cellNumberZ* equal cells regarding length)            
  cellNumberZ: 20                   
  # *discreisationX/Y/Z* only handled if *discretisationType* = d
  discretisationX:                 # sum has to be equal to dimension in x direction
  - 1
  - 2
  - 1
  - 1
  discretisationY:                 # sum has to be equal to dimension in y direction
  - 2
  - 3
  - 5
  discretisationZ:                 # sum has to be equal to dimension in z direction
  - 1
  - 1
  - 8
  # structure rang is used to get an order in partitioning, the higher the number the
  # less important is the layer or fault
  structureRank:                # list of layer, fault file names combined with a number
    horizon : 2                 # horizon is less important
    crack : 1                   # crack is more important
  structureWidth:               # list of fault file names combined with a number
    fracture1 : 2               # fault width of fracture1.csv would be 2 meter
structure:
  # list of file names including extension, line-wise with leading "- ". Blank if no files. 
  file:                             
  - horizon.asc                     # e.g. layer file
  - fracture1.csv                   # e.g. fault file
  - model-area.asc                  # e.g. mask file                    
  # list of file type with order corresponding to the file names, line-wise with
  # leading "- ". Valid types: layer, fault, mask. Blank if no files.
  type:                              
  - layer                           # e.g. layer for the layer file horizon.asc
  - fault                           # e.g. fault for the fault file crack.csv  
  - mask                            # e.g. mask  file model-area.asc
  # OPTIONAL: leave blank
  # list of file extensions with order corresponding to the file names, line-wise with
  # leading "- ". Valid extensions: csv, asc. Blank if no files. 
  extension:    
```

* 2d+ or 3d model

> ![2dplusOr3d](uploads/7c419db2a94aae150a2ae1dd025adeab/2dplusOr3d.png){: width=400px}


* Set model corner points and model dimension.

> ![gml-help-model-corners-and-size](uploads/35604bf09c3bbd244f71c3581bbcde62/gml-help-model-corners-and-size.png "Model basics" ){: width=400px}


* Choose the model discretization.

> ![gml-help-model-gridding](uploads/c345565c1a3c78f81c8022c2ef125b20/gml-help-model-gridding.png "Continues and tartan discretization"){ width=400px}


* Optional: Define fault width in meter.

> ![gml-fault-width](uploads/7a82a0f88f7a5c579876c2419a9a27fa/gml-fault-width.png){ width=400px}


* Optional: Define layer and fault rang in regard of partitioning.

> ![GeomodelatorGUI-Ranking-p1](uploads/79998eb2bda1cb8de81e3f9b6855c36c/GeomodelatorGUI-Ranking-p1.mp4){ width=400px}

> ![model-layer-fault-rang](uploads/6eb59adf130fd5d4133ecb739abf8f6e/model-layer-fault-rang.png){ width=400px}


**[<-Previous](Requirements)   |   [Index](home)   |   [Next->](Generate-model)**
