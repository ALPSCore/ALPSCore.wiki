# How to use the same Boost as ALPSCore? (a.k.a. "I've heard that ALPSCore provides Boost?")

## Introduction

CMake provides a way to make a library's dependencies *transitive*, and ALPSCore utilizes this capability. In short, if your code depends on ALPSCore and ALPSCore depends on some library, your code will also depend on that library — and the Makefiles generated for your project by CMake will take care of this dependency.

Things get a bit complicated if ALPSCore depends only on a *part* of a library, and your program depends on ALPSCore and on *another* part of the same library. The typical case is Boost.

## Using header-only Boost from your code

ALPSCore depends on header-only Boost, therefore the approach is identical to [[using transitive dependencies|How to utilize transitive dependencies]]: simply [[link with ALPSCore as usual|Tutorial: link]] and use Boost headers. [Boost headers `#include`d in your code](https://github.com/ALPSCore/ALPSCore/blob/master/tutorials/use_boost/use_boost_header.cpp#L13) will automatically be the ones used to build ALPSCore.

## Using Boost libraries from your code

ALPSCore does not use Boost binary libraries, but your code should use the same version of Boost as ALPSCore does. ALPSCore package tries its best to direct CMake to the correct version of Boost; all your need is:

1. Build and install the library according to the [[Installation instructions|Installation]]. ALPSCore will use Boost installed on your system.

2. Set the `ALPSCore_DIR` environment variable to point to the ALPSCore installation directory:
```sh
        $ export ALPSCore_DIR=/path/to/your/ALPSCore/Installation
```

3. Adapt a [sample `CMakeList.txt` file](https://github.com/ALPSCore/ALPSCore/blob/master/tutorials/use_boost/CMakeLists.txt) to reflect your code.

4. Compile the code as usual:
```sh
        $ mkdir build
        $ cd build
        $ cmake ..
```
[Boost headers `#include`d in your code](https://github.com/ALPSCore/ALPSCore/blob/master/tutorials/use_boost/use_boost_fs.cpp#L13) and the Boost will automatically be the ones used to build ALPSCore, and CMake will use the [correct Boost libraries](https://github.com/ALPSCore/ALPSCore/blob/master/tutorials/use_boost/CMakeLists.txt#L26).
