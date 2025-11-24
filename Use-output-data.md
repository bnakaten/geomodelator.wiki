**[<-Previous](Visualize-model)   |   [Index](home) |  [Next->](Digitalisation-and-static-model-building-in-FreeCAD)**

**Output files**
  
- VTK file with 3d model including all data: 2_output/model.vtu
- VTK files for all used layer surfaces:     2_output/layer-xx.vtu
- VTK files for all used fault surfaces:     2_output/fault-xx.vtu
- VTK files for all used seam surfaces:      2_output/seam-xx.vtu
    
 - Numpy array files with 3d model data
   * all:            2_output/model_all_data_numpy_array.npz
   * cell ids:       2_output/model_cell_id_numpy_array.npz
   * layer parition: 2_output/model_layer_parition_data_numpy_array.npz
   * fault parition: 2_output/model_fault_parition_data_numpy_array.npz
   * seam parition:  2_output/model_seam_parition_data_numpy_array.npz
    
 Note: 
 Example how to use the compressed numpy data arrays:

![Get more information about the Modulator output in Paraview](uploads/815ee4f53fe85cb991175a1257e381b6/simplescreenrecorder-2022-10-25_10.28.17.mp4 "Get more information about the Modulator output in Paraview")   
    
 ```
 lgrid = numpy.load('model_all_data_numpy_array.npz')
 model_data = lgrid['array1']
 ```

**Solve model with small partition clusters (group of cells)**

1. Use fix-bad-cells.py to reorganize small partition clusters to a bigger neighboring partition ((a) and (b)).

```
python fix-bad-cells.py --cs=6 --config=example/3d_mask/config.py example/3d_mask/2_output/model_detail_data_numpy_array.npz
```

2. Use gird2vtk.py to generate a Paraview compatible vkt file from numpy array ouptut of fix-bad-cells.py ((c) and (d)).

```
python grid2vtk.py model_fix-bad-cells-output.npz
```
![image458](uploads/007892d7f2f7b619beb8058f3cc13e70/image458.png)

**[<-Previous](Visualize-model)   |   [Index](home) |  [Next->](Digitalisation-and-static-model-building-in-FreeCAD)**
