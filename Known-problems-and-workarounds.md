# Cannot find HDF5 on Mac with CMake 3.6.0

##Symptoms
`cmake` fails with a message regarding inability to find HDF5 library.

##Possible reasons
CMake version 3.6.0 on Mac has a [known problem](https://cmake.org/pipermail/cmake/2016-July/063931.html): it may fail to find HDF5 properly.

##Workarounds
1. **Preferred**: Upgrade your CMake.
1. Set environment variable `HDF5_USE_SHLIB=yes` and rerun `cmake` (will not work for static builds).

#A project using ALPSCore crashes somewhere in Boost
##Symptoms
When running a program linked with ALPSCore, it crashes on SIGSEGV or SIGBUS,  with a mysterious error somewhere in Boost; something like this:

    > Process terminating with default action of signal 10 (SIGBUS)
    > Non-existent physical address at address 0x100023456
    > 0x100023456: boost::math::lanczos::lanczos_initializer::init::init() (in ..../libalps-accumulators.dylib)

(See, for example, [ALPSCore issue #251](https://github.com/ALPSCore/ALPSCore/issues/251)).

##Possible reasons
Is your project compiled with a C++11 compiler? Then ALPSCore must be compiled with C++11 too.
As discussed on [LLVM developers maillist](http://lists.llvm.org/pipermail/cfe-dev/2014-April/036260.html), the problem is common for any library that uses Boost.
##Solution
Have ALPSCore compiled by a C++11 compiler. 

If you installed ALPSCore from source, [re-run `cmake`](Installation#compilation-and-installation-procedure) with an additional argument
`-DCMAKE_CXX_FLAGS=-std=c++11`.

