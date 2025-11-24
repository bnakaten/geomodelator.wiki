**[<-Previous](Configuration)   |   [Index](home)   |   [Next->](Visualize-model)**

**Run geomodelator**

Go back to the geomodelator root directory.
```
cd ..
```
Then run geomodelator.
```
python geomodelator.py
```

**Output**

```
====================================
	Configuration
====================================

Output directory "2_output/" exists, content will be overwritten!


====================================
	Model
====================================
                          nx                   
                  P8                P7         
                 +-----------------+           
           ny   /|                /|           
               / |               / |           
           P5 /  |           P6 /  |   nz      
             +-----------------+   |           
             |   |             |   |           
             |   |             |   |           
             |   |P4           |   |P3         
             |   +-------------|---+           
             |  /              |  /            
             | /               | /             
             |/                |/              
             +-----------------+               
           P1                 P2               
                                               

Origin coordinate (x, y, z): (519145.24, 7691291.88, -1500)

Discretization (nx, ny, nz): (100, 100, 50)

Normalized model corner coordinates (x, y, z):
	P1 (0.0, 0.0, 0.0)
	P2 (10000.0, 0.0, 0.0)
	P3 (10000.0, 20000.0, 0.0)
	P4 (0.0, 20000.0, 0.0)
	P5 (0.0, 0.0, 1400.0)
	P6 (10000.0, 0.0, 1400.0)
	P7 (10000.0, 20000.0, 1400.0)
	P8 (0.0, 20000.0, 1400.0)


Rotation angle: 45.0


Best plane for interpoltion of layer values to the grid:

	interpolation plane xy	->	2_output/layer-i_m.vtu
	interpolation plane xy	->	2_output/layer-m_k.vtu

Best plane for interpoltion of fault values to the grid:

	interpolation plane xz	->	2_output/fault-1.vtu
	interpolation plane xz	->	2_output/fault-2.vtu
	interpolation plane xz	->	2_output/fault-3.vtu
	interpolation plane yz	->	2_output/fault-4.vtu
	interpolation plane xz	->	2_output/fault-5.vtu
	interpolation plane yz	->	2_output/fault-6.vtu
	interpolation plane xz	->	2_output/fault-71.vtu
	interpolation plane xz	->	2_output/fault-72.vtu
	interpolation plane xz	->	2_output/fault-9.vtu

====================================
	Generate layer partitions
====================================

Total number of partitions: 4 (0-3)


====================================
	Generate fault partitions
====================================

fault   	| partition number
------------------------------------
fault-1	| 4
fault-2	| 5
fault-3	| 6
fault-4	| 7
fault-5	| 8
fault-6	| 9
fault-71	| 10
fault-72	| 11
fault-9	| 12


====================================
	Generate seam partitions
====================================

seam   	| partition number
------------------------------------


====================================
	Generate Output
====================================

- VTK file with model including all data: 2_output/model.vtu
- VTK files for all used layer surfaces:     2_output/layer-xx.vtu
- VTK files for all used fault surfaces:     2_output/fault-xx.vtu
- VTK files for all used seam surfaces:      2_output/seam-xx.vtu

- Numpy array files with model data
	* all:            2_output/model_all_data_numpy_array.npz
	* cell ids:       2_output/model_cell_id_numpy_array.npz
	* layer parition: 2_output/model_layer_parition_data_numpy_array.npz
	* fault parition: 2_output/model_fault_parition_data_numpy_array.npz
	* seam parition:  2_output/model_seam_parition_data_numpy_array.npz


====================================
	All done!
====================================
```


**Errors**

Sometimes 


**[<-Previous](Configuration)   |   [Index](home)   |   [Next->](Visualize-model)**
