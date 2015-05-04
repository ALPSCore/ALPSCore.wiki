# How to link a program to ALPS

A typical simulation will rely on linking the simulation code to the libraries. This tutorial shows how to do this in the most simple case.

1. Build and install the library according to the [[Installation instructions|Installation]]

1. Determine the location of ALPSCore on your system and set the ALPSCore_DIR environment variable to its location:
    
        $ export ALPSCore_DIR=/location/to/your/ALPSCore/Installation
  
  The file ALPSCoreConfig.cmake should be in 

      $ ls $ALPSCore_DIR/share/ALPSCore/ALPSCoreConfig.cmake

1. Adapt a [[sample CMakeLists.txt|https://github.com/ALPSCore/ALPSCore/blob/master/tutorials/linking/CMakeLists.txt]] file to reflect your code

1. Compile the code using 
       
        $ cmake .
       
   Note: cmake recommends that you do not build in source. You can do that with  `mkdir build; cd build ; cmake ..`