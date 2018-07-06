# Selecting ALPSCore components

Sometimes, you need only part of functionality that is provided by ALPSCore. In case you do not need to have all ALPSCore components available (e.g., to reduce compilation time), there is a way to select components to build and install.

1. To exclude a component (and its testsuite) from being built, add
   it's name to CMake list `ALPS_MODULES_DISABLE`. For example, to exclude Accumulators and Monte Carlo components:
```sh
$ cmake .. -DALPS_MODULES_DISABLE=accumulators\;mc
```
(Note the backslash before the semicolon; otherwise the semicolon would confuse the shell.)

2. If some component depends on a disabled component, the dependent component refuses to build.
   One needs to disable all dependent components explicitly.

3. The client code may inspect CMake list `ALPSCore_COMPONENTS` after
   `find_package(ALPSCore)` to determine if a component is available. For example:
```cmake
cmake_minimum_required(VERSION 3.1)
project(my_project CXX)
# ...
find_package(ALPSCore REQUIRED) # request all available components
message("Available components: ${ALPSCore_COMPONENTS}")
set(some_component mc)
list(FIND ALPSCore_COMPONENTS ${some_component} idx_)
if (idx_ EQUAL -1)
   message("Component ${some_component} is not present")
endif()
```

4. The client C++ code also has preprocessor symbols `ALPS_HAVE_ALPS_*` defined,
   e.g. `ALPS_HAVE_ALPS_GF` or `ALPS_HAVE_ALPS_ACCUMULATORS`, if the corresponding
   component is built. Example usage:
```c++
#include <alps/config.hpp>
// ....
#if defined(ALPS_HAVE_ALPS_MC)
// Monte Carlo component is available
// ....
#endif
```
