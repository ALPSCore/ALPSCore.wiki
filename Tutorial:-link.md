# How to link a program to ALPSCore

A typical simulation will rely on linking the simulation code to the libraries. This tutorial shows how to do this in the most simple case.

1. Build and install the library according to the [[Installation instructions|https://github.com/ALPSCore/ALPSCore/blob/master/INSTALL.md]].

   **NOTE**: If your project uses C++11 features, it is [strongly recommended](Known-problems-and-workarounds#a-project-using-alpscore-crashes-somewhere-in-boost) that you have ALPSCore compiled with C++11 too.

1. Determine the location of ALPSCore on your system and set the ALPSCore_DIR environment variable to its location:
    
        $ export ALPSCore_DIR=/location/to/your/ALPSCore/Installation
  
  The file ALPSCoreConfig.cmake should be in 

      $ ls $ALPSCore_DIR/share/ALPSCore/ALPSCoreConfig.cmake

1. Adapt a [[sample CMakeLists.txt|https://github.com/ALPSCore/ALPSCore/blob/master/tutorials/linking/CMakeLists.txt]] file to reflect your code

1. Compile the code using 
       
        $ mkdir build
        $ cd build
        $ cmake ..
       
   Note: Although you could build the code in the same directory as your source resides (by simply typing `cmake .` in the source directory), it is not the recommended way, according to [CMake best practices](https://cmake.org/Wiki/CMake_FAQ#Out-of-source_build_trees).