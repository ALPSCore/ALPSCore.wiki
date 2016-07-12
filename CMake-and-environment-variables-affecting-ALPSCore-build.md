The CMake variables (settable via `-D`_variable_`=`_value_) that affect the build are:

| Variable | Default value | Comment |
| -------- |:-------------:| ------- |
| `CMAKE_CXX_COMPILER`    | (system default) | Path to C++ compiler executable. Can be set only once. |
| `CMAKE_INSTALL_PREFIX`  | `/usr/local`   | ALPSCore target install directory. |
| `CMAKE_BUILD_TYPE`      |                | Specifies build type; set to `Release` to maximize performance. |
| `BOOST_ROOT`            |                | Boost install directory. Set if CMake fails to find Boost. |
| `HDF5_ROOT`            |                | HDF5 install directory. Set if CMake fails to find HDF5. |
| `Boost_NO_SYSTEM_PATHS` | `false`        | Disable search in default system directories. Set if the wrong version of Boost is found. |
| `Boost_NO_BOOST_CMAKE`  | `false`     | Disable search for Boost CMake file. Set if the wrong version of Boost is found. |
| `Documentation`         | `ON`        | Build ALPSCore developer’s documentation. |
| `ENABLE_MPI`            | `ON`        | Enable MPI build.
| `Testing`               | `ON`        | Build unit tests (recommended). |
| `ALPS_BUILD_SHARED`     | `ON`        | Build ALPSCore as shared libraries. Mutually exclusive with `ALPS_BUILD_STATIC=ON`. |
| `ALPS_BUILD_STATIC`     | `OFF`       | Build ALPSCore as static libraries. Mutually exclusive with `ALPS_BUILD_SHARED=ON`. |



Also, the build is affected by the following environment variables:

| Variable   | Comment | 
| --------   | ------- |
| CXX        | Path to C++ compiler executable. Can be set only once. |
| BOOST_ROOT | Boost install directory. Set if CMake fails to find Boost. |
| HDF5_ROOT  | HDF5 install directory. Set if CMake fails to find HDF5. |
