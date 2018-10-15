# Can I use MPI in my program --- will it conflict with ALPSCore?

## Introduction

First of all, your code can use MPI perfectly fine. Moreover, ALPSCore may even help you to do it.

If you compiled ALPSCore with a regular (non-MPI) compiler, but requested MPI build, then your program can utilize the *transitive dependencies* feature of CMake (that is, if your code depends on ALPSCore and ALPSCore depends on some library, your code will also depend on that library — and the Makefiles generated for your project by CMake will take care of this dependency). If your project is linked with ALPSCore, it is linked with an MPI library.

If you compiled ALPSCore with an MPI compiler (such as `mpicxx`), you must compile your project using the same compiler: it will take care of finding the correct MPI libraries and header files for you.

Second, are you sure that you need to use MPI? If you are implementing some kind of parallel Monte Carlo simulation, you may want to consult the [[relevant tutorial|Tutorial: mc]].

## Using MPI from your code

ALPSCore provides a number of classes and free functions in `alps::mpi` namespace --- please refer to [ALPSCore Doxygen documentation](http://alpscore.org/doxygen_snapshot/html/namespacealps_1_1mpi.html). Otherwise, the approach is similar to the [generic linking example](Tutorial%3A-link). 

1. Build and install the library according to the [[Installation instructions|Installation]]; ALPSCore will try to use MPI by default.

2. Set the ALPSCore_DIR environment variable to point to the ALPSCore installation directory:
    
        $ export ALPSCore_DIR=/path/to/your/ALPSCore/Installation

3. Adapt a [sample `CMakeList.txt` file](https://github.com/ALPSCore/ALPSCore/blob/1e5014c455a2ca2e75524c6874bcd7acad81f3b2/tutorials/mpi/CMakeLists.txt) to reflect your code.

4. In your code, you must:
    1. [Include the header `alps/utilities/mpi.hpp`](https://github.com/ALPSCore/ALPSCore/blob/1e5014c455a2ca2e75524c6874bcd7acad81f3b2/tutorials/mpi/main.cpp#L9)
    2. [Initialize the MPI environment](https://github.com/ALPSCore/ALPSCore/blob/1e5014c455a2ca2e75524c6874bcd7acad81f3b2/tutorials/mpi/main.cpp#L16)
    3. [Request a communicator](https://github.com/ALPSCore/ALPSCore/blob/1e5014c455a2ca2e75524c6874bcd7acad81f3b2/tutorials/mpi/main.cpp#L19)

5. In your code, you may use:
    1. Member methods of `alps::mpi::communicator` class, [such as `comm.size()`](https://github.com/ALPSCore/ALPSCore/blob/1e5014c455a2ca2e75524c6874bcd7acad81f3b2/tutorials/mpi/main.cpp#L23)
    2. Conventional MPI calls, but provide an instance of `alps::mpi::communicator` as the communicator argument (it will be converted to an MPI communicator impolicitly) --- see [the corresponding example](https://github.com/ALPSCore/ALPSCore/blob/1e5014c455a2ca2e75524c6874bcd7acad81f3b2/tutorials/mpi/main.cpp#L41,L42)

6. Compile the code as usual:
       
        $ mkdir build
        $ cd build
        $ cmake ..

