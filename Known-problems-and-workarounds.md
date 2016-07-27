# Cannot find HDF5 on Mac with CMake 3.6.0

##Description

CMake version 3.6.0 on Mac has a [known problem](https://cmake.org/pipermail/cmake/2016-July/063931.html): it may fail to find HDF5 properly.

##Symptoms
`cmake` fails with a message regarding inability to find HDF5 library.

##Workarounds:

1. **Preferred**: Upgrade your CMake.
1. Set environment variable `HDF5_USE_SHLIB=yes` and rerun `cmake` (will not work for static builds).
