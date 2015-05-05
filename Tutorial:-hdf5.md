# How to use hdf5

ALPSCore provide a set of utilities to simplify access to hdf5, a [[standard file format|http://en.wikipedia.org/wiki/Hierarchical_Data_Format]] designed to store large amount of numerical data in a hierarchical format.

## Examples

* [[Save/load scalars and vectors|https://github.com/ALPSCore/ALPSCore/blob/master/tutorials/hdf5/simple_hdf5/main.cpp#L16]] - This examples shows how to read and write simple data using hdf5. The library support primitive types (e.g. int, double, float) and many standard types (e.g. std::string, std::vector). It also support conversions between reads and writes (e.g. int -> double, double -> std::complex<double>).
