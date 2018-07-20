The CMake variables (settable via `-D`_variable_`=`_value_) that affect the build are:

| Variable | Default value | Comment |
| -------- |:-------------:| ------- |
| `CMAKE_CXX_COMPILER`    | (system default) | Path to C++ compiler executable. Clear the build directory and rerun CMake if you changed this. |
| `CMAKE_INSTALL_PREFIX`  | `/usr/local`   | ALPSCore target install directory. |
| `CMAKE_BUILD_TYPE`      |  `RelWithDebInfo` | Specifies build type (setting it to `Release` might yield a better performance, but would make debugging hard)|
| `BOOST_ROOT`            |                | Boost install directory. Set if CMake fails to find Boost. |
| `Boost_NO_SYSTEM_PATHS` | `false`        | Set to `true` to disable search in default system directories, if the wrong version of Boost is found. |
| `Boost_NO_BOOST_CMAKE`  | `false`     | Set to `true` to disable search for Boost CMake file, if the wrong version of Boost is found. |
| `Documentation`         | `ON`        | Build ALPSCore developer’s documentation (`OFF` to not build). |
| `ENABLE_MPI`            | `ON`        | Enable MPI build (`OFF` to disable).
| `Testing`               | `ON`        | Build unit tests &mdash; recommended! (Set to `OFF` to skip building tests). |
| `ALPS_BUILD_TYPE`     | `dynamic`        | Can be `dynamic` or `static`: Build ALPSCore as dynamic (a.k.a. "shared") or as static libraries, respectively. It is advised to remove `CMakeCache.txt` and rerun CMake if you changed this.|
| `EIGEN3_INCLUDE_DIR` |    | Location of Eigen3 headers (containing `Eigen` subdirectory)|
| `Eigen3_DIR`         |    | Location of CMake-based Eigen3 installation (containing `Eigen3Config.cmake`)
| `ALPS_INSTALL_EIGEN` | `no` | set to `yes` to request downloading and co-installation of Eigen3 |
| `ALPS_EIGEN_UNPACK_DIR` | (autodetected) | directory where to unpack Eigen3 for co-installation |
| `ALPS_EIGEN_TGZ_FILE`   | (autodetected) | location of Eigen3 archive to unpack |

Also, the build is affected by the following environment variables (but the CMake variables listed above take precedence):

| Variable     | Comment | 
| --------     | ------- |
| `CXX`        | Path to C++ compiler executable. Clear the build directory and rerun CMake if you changed this.|
| `BOOST_ROOT` | Boost install directory. Set if CMake fails to find Boost. |
| `HDF5_ROOT`  | HDF5 install directory. Set if CMake fails to find HDF5. |
| `Eigen3_DIR` | Eigen3 install directory. Set if you use CMake-based installation of Eigen3 |
