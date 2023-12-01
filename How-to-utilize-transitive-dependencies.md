# How to utilize ALPSCore's own dependencies (a.k.a. "I've heard that ALPSCore provides Eigen?")

## Introduction

CMake provides a way to make a library's dependencies *transitive*, and ALPSCore utilizes this capability. In short, if your code depends on ALPSCore and ALPSCore depends on some library, your code will also depend on that library — and the Makefiles generated for your project by CMake will take care of this dependency.

## Using Eigen from your code

The approach is virtually identical to the [generic linking example](Tutorial%3A-link). 

1. Build and install the library according to the [Installation instructions](https://github.com/ALPSCore/ALPSCore/blob/master/INSTALL.md). ALPSCore will use Eigen installed on your system.

2. Set the ALPSCore_DIR environment variable to point to the ALPSCore installation directory:
    
        $ export ALPSCore_DIR=/path/to/your/ALPSCore/Installation

3. Adapt a [sample `CMakeList.txt` file](https://github.com/ALPSCore/ALPSCore/blob/705c24aed8f33f03f65bf3c92733d2ef0460ff19/tutorials/use_eigen/CMakeLists.txt) to reflect your code.

4. Compile the code as usual:
       
        $ mkdir build
        $ cd build
        $ cmake ..

[Eigen headers `#include`d in your code](https://github.com/ALPSCore/ALPSCore/blob/705c24aed8f33f03f65bf3c92733d2ef0460ff19/tutorials/use_eigen/use_eigen.cpp#L10) will automatically be the ones used to build ALPSCore.
