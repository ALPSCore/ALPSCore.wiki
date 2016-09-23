# How to use hdf5

ALPSCore provide a set of utilities to simplify access to hdf5, a [[standard file format|http://en.wikipedia.org/wiki/Hierarchical_Data_Format]] designed to store large amount of numerical data in a hierarchical format.

## Examples

* [[Save/load scalars and vectors|https://github.com/ALPSCore/ALPSCore/blob/master/tutorials/hdf5/simple_hdf5/main.cpp#L16]] - This examples show how to read and write simple data using hdf5. The library support primitive types (e.g. `int`, `double`, `float`) and many standard types (e.g. `std::string`, `std::vector`). It also support conversions between reads and writes (e.g. `int` &rarr; `double`, `double` &rarr; `std::complex<double>`).

  Are you curious how the data looks in HDF5 file? Look at the [[HDF5 dump for standard types save/load tutorial]].

* [Save/load objects of user-defined types](https://github.com/ALPSCore/ALPSCore/tree/master/tutorials/hdf5/custom_hdf5) - This example shows how to store and restore an object of [your own class](https://github.com/ALPSCore/ALPSCore/blob/master/tutorials/hdf5/custom_hdf5/main.cpp#L21). All you need is to define your own [`save()`](https://github.com/ALPSCore/ALPSCore/blob/master/tutorials/hdf5/custom_hdf5/main.cpp#L73) and [`load()`](https://github.com/ALPSCore/ALPSCore/blob/master/tutorials/hdf5/custom_hdf5/main.cpp#L81) methods.

  For the curious, look at [[HDF5 dump for a saved custom-type object]].