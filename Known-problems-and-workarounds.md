# Build fails when compiling legacy Accumulators with a message "Killed" or "Terminated"

## Symptoms
Compilation fails without any apparent reason, no compilation error is printed. The build output looks like this:
```diff
 Scanning dependencies of target alps-accumulators
 [ 27%] Building CXX object accumulators/CMakeFiles/alps-accumulators.dir/src/wrapper_set_hdf5.cpp.o
-g++: fatal error: Killed signal terminated program cc1plus
-compilation terminated.
 make[2]: *** [accumulators/CMakeFiles/alps-accumulators.dir/src/wrapper_set_hdf5.cpp.o] Error 1
 make[1]: *** [accumulators/CMakeFiles/alps-accumulators.dir/all] Error 2
 make: *** [all] Error 2
```

## Possible reasons
The compiler has likely run out of memory. This is especially likely in restricted environments, such as a login node on a cluster, or an interactive cluster job, or virtual machine instance or a container.

You can verify the amount of available memory using commands `free -m` and `ulimit -d` (in bash) or `limit datasize` (in csh).

## Additional information

See the discussion in [issue #610](https://github.com/ALPSCore/ALPSCore/issues/610).

## Solution

To compile ALPSCore successfully, `g++` needs at least 2-3 GB of RAM. Consider increasing the memory limits, or compiling the library on a different node. 


# Project that uses ALPSCore on MacOS (OS X) fails in CMake stage

## Symptoms

You are building your project using the same default C++ compiler that you used to build ALPSCore. However, running CMake on your project fails with the message similar to:

```
The C++ compiler used to build your project should exactly match the C++
compiler that was used to build ALPSCore.
ALPSCore C++ compiler ID: AppleClang
ALPSCore C++ compiler version: 7.0.2.7000181
Current C++ compiler ID: Clang
Current C++ compiler version: 7.0.2.7000181
Current C++ compiler:    /Applications/Xcode.app/Contents/Developer/Toolchains/XcodeDefault.xctoolchain/usr/bin/c++
```

## Possible reasons

Does your project's `CMakeLists.txt` contain the following line?
```
cmake_minimum_required (VERSION 2.8.12)
```

CMake changed the way it describes MacOS compiler around CMake 3.0. If ALPSCore is compiled with CMake 3.1+, but your project requests behavior as of CMake 2.8.12, CMake [mis-]detects a compiler mismatch.

## Additional information

See [the corresponding CMake policy](https://cmake.org/cmake/help/v3.0/policy/CMP0025.html), and the discussion in [issue #424](https://github.com/ALPSCore/ALPSCore/issues/424) and [issue #444](https://github.com/ALPSCore/ALPSCore/issues/444).

## Solution

Change the requested CMake version by setting `cmake_minimum_required (VERSION 3.1)` (you may get a [skeletal `CMakeLists.txt` file](https://github.com/ALPSCore/ALPSCore/blob/master/tutorials/linking/CMakeLists.txt) from [ALPSCore tutorial](./Tutorial%3A-link)).

# Compilation failure in C++14 mode (when using Boost <= 1.58)

## Symptoms

As discussed in [issue #465](https://github.com/ALPSCore/ALPSCore/issues/465#issuecomment-378250432) and [issue #497](https://github.com/ALPSCore/ALPSCore/issues/497): the compilation fails with messages like

```
Building CXX object accumulators/CMakeFiles/alps-accumulators.dir/src/accumulator_wrapper.cpp.o
.../params/src/dict_value.cpp:181:17: error: 
call to 'apply_visitor' is ambiguous
                boost::apply_visitor(print_visitor(s), dv.val_);
                       ^~~~~~~~~~~~~~~~~~~~
/usr/include/boost/variant/detail/apply_visitor_unary.hpp:82:1: note: candidate function [with Visitor = alps::params_ns::(anonymous
      namespace)::print_visitor, Visitable = const
      boost::variant<boost::detail::variant::over_sequence<boost::mpl::l_item<mpl_::long_<17>,
      alps::params_ns::detail::None, boost::mpl::l_item<mpl_::long_<16>, bool,
      boost::mpl::l_item<mpl_::long_<15>, int,
      boost::mpl::l_item<mpl_::long_<14>, unsigned int,
      boost::mpl::l_item<mpl_::long_<13>, long,
      boost::mpl::l_item<mpl_::long_<12>, unsigned long,
      boost::mpl::l_item<mpl_::long_<11>, float,
      boost::mpl::l_item<mpl_::long_<10>, double,
      boost::mpl::l_item<mpl_::long_<9>, std::basic_string<char>,
      boost::mpl::l_item<mpl_::long_<8>, std::vector<bool, std::allocator<bool>
      >, boost::mpl::l_item<mpl_::long_<7>, std::vector<int, std::allocator<int>
      >, boost::mpl::l_item<mpl_::long_<6>, std::vector<unsigned int,
      std::allocator<unsigned int> >, boost::mpl::l_item<mpl_::long_<5>,
      std::vector<long, std::allocator<long> >,
      boost::mpl::l_item<mpl_::long_<4>, std::vector<unsigned long,
      std::allocator<unsigned long> >, boost::mpl::l_item<mpl_::long_<3>,
      std::vector<float, std::allocator<float> >,
      boost::mpl::l_item<mpl_::long_<2>, std::vector<double,
      std::allocator<double> >, boost::mpl::l_item<mpl_::long_<1>,
      std::vector<std::basic_string<char>,
      std::allocator<std::basic_string<char> > >, boost::mpl::l_end> > > > > > >
      > > > > > > > > > > >>]
.......
```

## Possible reasons

This is a [known bug in Boost 1.58](https://svn.boost.org/trac10/ticket/11251), see https://svn.boost.org/trac10/ticket/11251 . 

## Solution

As of 3-Apr-2018: If possible, try to use a newer version of Boost (1.59+) or stick to C++11 for the time being, till a workaround is implemented in ALPSCore.

# Lack of thread-safety in ALPSCore accumulators code

## Symptoms
Your multithreaded program (that uses OpenMP or HPX or ... — in short, any [shared-memory programming model](https://en.wikipedia.org/wiki/Parallel_programming_model#Shared_memory)) experience intermittent, hard-to-reproduce issues.

## Possible reasons

Currently, ALPSCore is written in C++03 (transition to C++11 is underway as of Dec-1-2017). C++03 abstract machine lacks any notion of threads and shared memory. Therefore, we must issue the following 
***warning:** Some parts of ALPSCore are known to be currently thread-unsafe.
These include `alps::accumulators::accumulator_set` class and Monte Carlo
simulation class `alps::mcbase`. Using them in a multi-threaded context
will result in intricate, hard-to-find bugs.*

This situation is expected to change shortly.

## Workarounds

Essentially, it becomes the library caller's responsibility to ensure the thread-safety. The exact way of doing this depends on the mutlithreaded framework that you use: please see the [relevant discussion](https://github.com/ALPSCore/ALPSCore/issues/372#issuecomment-344308056).

# Cannot find HDF5 on Mac with CMake 3.6.0

## Symptoms
`cmake` fails with a message regarding inability to find HDF5 library.

## Possible reasons
CMake version 3.6.0 on Mac has a [known problem](https://cmake.org/pipermail/cmake/2016-July/063931.html): it may fail to find HDF5 properly.

## Workarounds
1. **Preferred**: Upgrade your CMake.
1. Set environment variable `HDF5_USE_SHLIB=yes` and rerun `cmake` (will not work for static builds).

# A project using ALPSCore crashes somewhere in Boost
## Symptoms
When running a program linked with ALPSCore, it crashes on SIGSEGV or SIGBUS,  with a mysterious error somewhere in Boost; something like this:

    > Process terminating with default action of signal 10 (SIGBUS)
    > Non-existent physical address at address 0x100023456
    > 0x100023456: boost::math::lanczos::lanczos_initializer::init::init() (in ..../libalps-accumulators.dylib)

(See, for example, [ALPSCore issue #251](https://github.com/ALPSCore/ALPSCore/issues/251)).

## Possible reasons
Is your project compiled with a C++11 compiler? Then ALPSCore must be compiled with C++11 too.
As discussed on [LLVM developers maillist](http://lists.llvm.org/pipermail/cfe-dev/2014-April/036260.html), the problem is common for any library that uses Boost.
## Solution
Have ALPSCore compiled by a C++11 compiler. 

If you installed ALPSCore from source, [re-run `cmake`](Installation#compilation-and-installation-procedure) with an additional argument
`-DCMAKE_CXX_FLAGS=-std=c++11`.

# Some HDF5-related tests fail

## Symptoms
When using HDF5 v.1.10.0-patch1 (e.g., default MacPorts HDF5 package) some tests fail in `make test`.

## Possible reasons
HDF5 v.1.10.0-patch1 has a [known problem](https://lists.phys.ethz.ch/pipermail/comp-phys-alps-users/2016/003145.html). See [issue #290 discussion](https://github.com/ALPSCore/ALPSCore/issues/290#issuecomment-280447517) for more information.

## Workarounds
1. **Preferred**: Do not use HDF5 1.10.0-patch1; use HDF5 1.18 (e.g., MacPort [`hdf5-18`](https://www.macports.org/ports.php?by=name&substr=hdf5-18));

1. Download the source, patch and build HDF5; the patch can be found in the [issue #290 discussion](https://github.com/ALPSCore/ALPSCore/issues/290#issuecomment-280449046).


# Compilation with IBM's `xlc++` compiler (e.g., on IBM Power8) fails

## Symptoms
Running `make` fails shortly, with some unintelligible errors from inside `Boost`, like this:
```
In file included from ..../boost/lexical_cast.hpp:30:
[...]
In file included from ..../boost/range/concepts.hpp:19:
..../boost/concept_check.hpp:70:3: error: pasting formed 'BOOST_PP_SEQ_SIZE_0(', an invalid preprocessing token
  BOOST_concept(Integer, (T))
  ^
```

## Possible reasons
This is a [problem known by Boost](https://svn.boost.org/trac/boost/ticket/12310) and [IBM](http://www-01.ibm.com/support/docview.wss?uid=swg27047524) (see also ["Building Boost libraries using the xlcpp toolset..."](https://www.ibm.com/developerworks/library/i-building-boost-libraries-using-xlcpp-toolset-trs/index.html)).

## Workarounds
Add the following to your compilation flags: `-qnoxlcompatmacros`. Your CMake invocation can look like:
```
$ cmake -DCMAKE_CXX_FLAGS='-qnoxlcompatmacros' /path/to/alpscore/sources
```

# Compilation with IBM's `xlc++` compiler (e.g., on IBM Power8) issues warnings about lost optimization opportunities

## Symptoms
When `make` is running, multiple compiler warnings are seen, like this:
```
Additional optimization may be attained by recompiling and specifying MAXMEM option with a value greater than 8192
```

## Possible reasons
`xlc++` by default limits the memory available for `-O2` optimization to 8192 KB.

## Workarounds
You can allow the compiler to use all available memory, by setting a compiler option `-qmaxmem` to `-1`, like this:
```
$ cmake -DCMAKE_CXX_FLAGS='-qmaxmem=-1 -qnoxlcompatmacros' /path/to/alpscore/sources
```
