This page will be expanded and changed as necessary, and not least due to a [users' and developers' feedback](https://github.com/ALPSCore/ALPSCore/issues). As of now, the basic guidelines are:

* The project uses CMake as its build system.

* Contributed code should be structured as described in [Repository structure](Repository-structure).

* Any new code should be accompanied by a unit test using [Google Test](https://github.com/google/googletest).

* The only allowed [dependencies](Installation#prerequisites) are [Eigen3](http://eigen.tuxfamily.org/index.php), header-only [Boost](http://boost.org), HDF5 and MPI.

* Introducing dependencies on Boost libraries that are [not header-only](http://www.boost.org/doc/libs/1_61_0/more/getting_started/unix-variants.html#header-only-libraries) is not allowed.

* The language is C++11 (if you really, really need to go beyond C++11, [let's discuss](https://github.com/ALPSCore/ALPSCore/issues)).
  
  However, the source must be compilable by at least C++14 compiler.

* Make sure that your code compiles cleanly with warnings enabled ("`-Wall`" in many compilers).

* Consider compiling your code with g++ option "[`-Weffc++`](https://gcc.gnu.org/onlinedocs/gcc/C_002b_002b-Dialect-Options.html)": [some errors](https://github.com/ALPSCore/ALPSCore/issues/322#issuecomment-308554348) can be caught early this way. Unfortunately, both library headers and ALPSCore own headers generate warnings with this option: you may need to filter the compiler output.