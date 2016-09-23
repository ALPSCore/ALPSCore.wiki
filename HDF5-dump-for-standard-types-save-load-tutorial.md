```SQL
HDF5 "measurements.h5" {
GROUP "/" {
   GROUP "scalars" {
      DATASET "complex" {
         DATATYPE  H5T_IEEE_F64LE
         DATASPACE  SIMPLE { ( 2 ) / ( 2 ) }
         DATA {
         (0): 1, -1
         }
         ATTRIBUTE "__complex__" {
            DATATYPE  H5T_STD_I8LE
            DATASPACE  SCALAR
            DATA {
            (0): 1
            }
         }
      }
      DATASET "double" {
         DATATYPE  H5T_IEEE_F64LE
         DATASPACE  SCALAR
         DATA {
         (0): 6.28
         }
      }
      DATASET "int" {
         DATATYPE  H5T_STD_I32LE
         DATASPACE  SCALAR
         DATA {
         (0): 500
         }
      }
      DATASET "string" {
         DATATYPE  H5T_STRING {
            STRSIZE H5T_VARIABLE;
            STRPAD H5T_STR_NULLTERM;
            CSET H5T_CSET_ASCII;
            CTYPE H5T_C_S1;
         }
         DATASPACE  SCALAR
         DATA {
         (0): "ALPSCore"
         }
      }
   }
   GROUP "vectors" {
      DATASET "double" {
         DATATYPE  H5T_IEEE_F64LE
         DATASPACE  SIMPLE { ( 10 ) / ( 10 ) }
         DATA {
         (0): 0, 0.5, 1, 1.5, 2, 2.5, 3, 3.5, 4, 4.5
         }
      }
      DATASET "int" {
         DATATYPE  H5T_STD_I32LE
         DATASPACE  SIMPLE { ( 10 ) / ( 10 ) }
         DATA {
         (0): 0, 2, 4, 6, 8, 10, 12, 14, 16, 18
         }
      }
   }
}
}
```
