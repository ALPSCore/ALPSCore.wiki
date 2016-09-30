This page will be expanded and changed as necessary, and not least due to a [users' and developers' feedback](https://github.com/ALPSCore/ALPSCore/issues). As of now, the basic guidelines are:

* The project uses CMake as its build system.
* Contributed code should be structured as described in [Repository structure](Repository-structure).
* Any new code should be accompanied by a unit test using [Google Test](https://github.com/google/googletest).
* The only allowed [dependencies](Installation#prerequisites) are [Boost](http://boost.org), HDF5 and MPI.
* Introducing dependencies on Boost libraries that are [not header-only](http://www.boost.org/doc/libs/1_61_0/more/getting_started/unix-variants.html#header-only-libraries) is discouraged unless really necessary.
* The language is C++03 (if you really, really need to use a C++11 feature, [let's discuss](https://github.com/ALPSCore/ALPSCore/issues) . Careful with [boost, clang, and c++-11](https://github.com/ALPSCore/ALPSCore/issues/251)).
