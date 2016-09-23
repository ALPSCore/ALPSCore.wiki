Here is an HDF5 dump of the file created by saving a custom-type object (under name `/user/mymatrix`):
```SQL
HDF5 "measurements.h5" {
GROUP "/" {
   GROUP "user" {
      GROUP "mymatrix" {
         DATASET "data" {
            DATATYPE  H5T_IEEE_F64LE
            DATASPACE  SIMPLE { ( 2, 3 ) / ( 2, 3 ) }
            DATA {
            (0,0): 0, 10, 20,
            (1,0): 1, 11, 21
            }
         }
         DATASET "ncols" {
            DATATYPE  H5T_STD_U64LE
            DATASPACE  SCALAR
            DATA {
            (0): 2
            }
         }
         DATASET "nrows" {
            DATATYPE  H5T_STD_U64LE
            DATASPACE  SCALAR
            DATA {
            (0): 3
            }
         }
      }
   }
}
}
```
