# How to use parameters

A typical simulation will need a series of parameters to define its behavior. For example: the filename for an output, the seed for a random number generator, the number of iterations to perform. The alps::params module allows to represent the parameters for the simulations and manage them from different sources (e.g. command-line, source code, file, ...).

## Examples

* **[[Setting parameters from command-line options|https://github.com/ALPSCore/ALPSCore/blob/master/tutorials/params/cmd_params/main.cpp#L28]]** - This example shows how to read parameters from the command-line, validate them and provide a help message. This is particularly useful when you studying how the code behaves when changing values of the parameters, or when one wants to automate (through python or shell scripts) running the code through different sets of parameter configurations.

* **[[Setting parameters programmatically|https://github.com/ALPSCore/ALPSCore/blob/master/tutorials/params/code_params/main.cpp#L16]]** - This example shows how to read/change parameters within your C/C++ program. This can be useful when validating parameters, making sure they fit some constrain, or when calculating missing parameters based on the given ones.

* **[[Setting parameters from a .ini file|https://github.com/ALPSCore/ALPSCore/blob/master/tutorials/params/ini_params/main.cpp#L24]]** - This example shows how to read parameters from a .ini file. This can be useful to switch between different configurations, or when iterating to try and find an optimal set of parameters.

* **[[Reading/writing from an hdf5 file|https://github.com/ALPSCore/ALPSCore/blob/master/tutorials/params/hdf5_params/main.cpp#L18]]** - This examples shows how to read/write parameters from an hdf5 file. This is typically use to save/restore the state of some computation. As of now, the hdf5 file format is supported within the same version of ALPSCore, but not between different versions.

## References

For details and the complete set of functionality supported, you can refer to the doxygen documentation.