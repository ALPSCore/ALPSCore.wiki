# How to use the same Boost as ALPSCore? (a.k.a. "I've heard that ALPSCore provides Boost?")

## Introduction

CMake provides a way to make a library's dependencies *transitive*, and ALPSCore utilizes this capability. In short, if your code depends on ALPSCore and ALPSCore depends on some library, your code will also depend on that library — and the Makefiles generated for your project by CMake will take care of this dependency.

Things get a bit complicated if ALPSCore depends only on a *part* of a library, and your program depends on ALPSCore and on *another* part of the same library. The typical case is Boost.

## Using header-only Boost from your code

ALPSCore depends on header-only Boost, therefore the approach is identical to [[using transitive dependencies|How to utilize transitive dependencies]]: simply [[link with ALPSCore as usual|Tutorial: link]] and use Boost headers. [Boost headers `#include`d in your code](https://github.com/ALPSCore/ALPSCore/blob/master/tutorials/use_boost/use_boost_header.cpp#L13) will automatically be the ones used to build ALPSCore.

## Using Boost libraries from your code

ALPSCore does not use Boost binary libraries, but your code should use the same version of Boost as ALPSCore does. If ALPSCore module [is requested](https://github.com/ALPSCore/ALPSCore/blob/master/tutorials/use_boost/CMakeLists.txt#L13) *before* [Boost](https://github.com/ALPSCore/ALPSCore/blob/master/tutorials/use_boost/CMakeLists.txt#L28), the ALPSCore package tries its best to direct CMake to the correct version of Boost (to be more specific, the hints that has been given to ALPSCore to find Boost during ALPSCore build get remembered passed to the invocation of `find_package(Boost)` in your CMake script). To catch any discrepancies, you should [explicitly request the same version of Boost as was used to build ALPSCore](https://github.com/ALPSCore/ALPSCore/blob/master/tutorials/use_boost/CMakeLists.txt#L28); it is stored in the CMake variable `ALPSCore_BOOST_VERSION`.

That means, to avoid problems when using Boost libraries in your code that also uses ALPSCore, you should:

1. Build and install the library according to the [[Installation instructions|Installation]]. ALPSCore will use Boost installed on your system. If necessary, set CMake or environment variables that will hint CMake to find the version of Boost you are going to use for your application (those variables are listed in the [`findBoost` manual](https://cmake.org/cmake/help/latest/module/FindBoost.html).

2. Set the `ALPSCore_DIR` environment variable to point to the ALPSCore installation directory:
```sh
        $ export ALPSCore_DIR=/path/to/your/ALPSCore/Installation
```

3. Adapt a [sample `CMakeList.txt` file](https://github.com/ALPSCore/ALPSCore/blob/master/tutorials/use_boost/CMakeLists.txt) to reflect your code. Especially, [request exactly the same Boost version as was used by ALPSCore](https://github.com/ALPSCore/ALPSCore/blob/master/tutorials/use_boost/CMakeLists.txt#L28).

4. Compile the code as usual:
```sh
        $ mkdir build
        $ cd build
        $ cmake ..
```
[Boost headers `#include`d in your code](https://github.com/ALPSCore/ALPSCore/blob/master/tutorials/use_boost/use_boost_fs.cpp#L13) and the Boost will automatically be the ones used to build ALPSCore, and CMake will use the [correct Boost libraries](https://github.com/ALPSCore/ALPSCore/blob/master/tutorials/use_boost/CMakeLists.txt#L30).

