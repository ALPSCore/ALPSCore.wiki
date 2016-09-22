# How to write a Monte Carlo simulation

These set of example will cover the basics of how to setup a simple mc simulation. It will not cover any of the physics, just the software framework (e.g. how to setup the calculation, how to gather the measurements, how to run on MPI).

## Examples

* [[Simple simulation|https://github.com/ALPSCore/ALPSCore/blob/master/tutorials/mc/simple_mc/main.cpp#L85]] - This example shows a very simple simulation. It takes data from a uniform distribution and measures the mean and the variance. It uses parameters to configure the simulation run, it defines what to do at each MC step, and it uses accumulators to collect the result.
* [Simple MPI-parallelized simulation](https://github.com/ALPSCore/ALPSCore/blob/master/tutorials/mc/simple_mc_mpi/main.cpp#L87) - The same very simple simulation as above, but parallelized via MPI. Notice how small are [the differences from the sequential example](https://github.com/ALPSCore/ALPSCore/blob/master/tutorials/mc/simple_mc_mpi/diff_with_sequential.diff)!

* [[1D Ising simulation with checkpointing|https://github.com/ALPSCore/ALPSCore/blob/master/tutorials/mc/ising_mc/main.cpp]] - A short simulation that uses the 1D ising model and supports checkpointing.
