The ALEA library (namespace `alps::alea`) is the next-generation statistics
library for Markov chain Monte Carlo calculations in the ALPS core libraries.
It is intended to supersede the old accumulators library
(namespace `alps::accumulators`), which is still supported for backwards
compatibility.  It provides significant runtime speed-ups for all of its
accumulator types, improving compile times, as well as featuring support for
complex random variables, non-linear propogation of uncertainty and statistical
hypothesis testing as a way to compare stochastic results

In Monte Carlo simulations, we are interested in obtaining statistical
properties of some random vector `X` with `k` components by estimating
it from a sequence of `N` samples or "measurements" `x = { x[0], x[1], ..., x[N-1] }`.
Typically, `N` is so large that retaining the individual sample points
is impossible or at least impractical. ALEA accumulators provides a workaround
by retaining only certain aggregates of the measurements by performing
reductions over the measurements on the fly, one measurement at a
time.

Types of accumulators
---------------------
ALEA defines a number of accumulators, which differ in the stored
statistical estimates and associated runtime and memory cost.
They represent commonly used cases ranging from fast and memory efficient to slow
but precise. In all accumulators, `size()` returns the number of components `k`, 
`count()` returns the number of measurements `N`, and `batch_size()` returns
the current batch size `B`:

  | Accumulator    | Runtime    | Memory     | `mean` | `var` | `cov` | `tau` |
  | -------------- | ---------- | ---------- | :----: | :---: | :---: | :---: |
  | `mean_acc`     | `N`        | `k`        |   X    |       |       |       |
  | `var_acc`      | `N`        | `k`        |   X    |   X   |       |       |
  | `cov_acc`      | `N`        | `k`        |   X    |   X   |   X   |       |
  | `autocorr_acc` | `a N`      | `k log(N)` |   X    |   X   |   X   |   X   |
  | `batch_acc`    | `a N`      | `k b`      |   X    |   X   |   X   |  (X)  |


The following statistcal estimates are available:

  - `mean`: sample mean
  - `count`: number of samples (whenever `mean` is available)
  - `var`: bias-corrected sample variance
  - `stderror`: standard error of the mean (whenever `var` is available)
  - `cov`: bias-corrected sample variance--covariance matrix
  - `tau`: integrated autocorrelation time


Accumulators and results
------------------------
Most accumulators (`mean_acc`) have a matching result class (`mean_result`).
Accumulators and results differ conceptually and thus have almost orthogonal
functionality:

 - accumulators support adding data to it, but no statistical estimates are
   available and no transformations can be performed on it.

 - results do not support adding data, but one can perform transformations
   and reductions on it, as well as extracting mean, variance, etc.

To obtain a result from an accumulator, the accumulators provide both a
`result()` and a `finalize()` method, where

 1. the `result()` method creates an intermediate result, which leaves the
    accumulator untouched and thus must involve a copy of the data, while

 2. the `finalize()` method invalidates the accumulator and thus allows to
    repurpose its data as the simulation result.  The `reset()` method then
    re-creates an empty accumulator with the same size.


Transformation and propagation of uncertainty
---------------------------------------------
Transformations on results can be mediated using the `transform` method,
which takes a `transformer` instance.  Schematically:

    OutResult transform(PropagationStrategy str, Transformer t, InResult in);

Care has to be taken to correctly propagate the uncertainties. `alps::alea`
provides the following strategies, which differ in demand on the results,
complexity, and quality of bias correction:

  | Strategy         | Prior | Bias   | Requires  | Invoc. |
  | -----------------|-------|--------|-----------|--------|
  | `no_prop`        | any   | -      | `mean()`  | 1      |
  | `linear_prop`    | Gauss | 1      | `var()`   | k      |
  | `sampling_prop`  | Gauss | 1/S    | `var()`   | S      |
  | `jackknife_prop` | any   | 1/b    | `batch()` | b      |
  | `bootstrap_prop` | any   | 1/S    | `batch()` | S      |

Transformations must have one argument; functions of multiple random
variables (X,Y) can be realized by grouping the arguments together using
`alps::alea::join` and then applying the transform on the combined result.


Reduction and serialization
---------------------------
All estimators support reduction (averaging over elements) through the
`reduce()` method, which takes the abstract `alps::alea::reducer` interface.
Depending on the implementation of the reducer, the reduction is performed
over different instances (threads, processes, etc.) using MPI, OpenMP, shell
etc.

Similarly, all estimators support serialization (converting to permanent
format) though the `serialize()` method, which takes the abstract
`alps::alea::serializer` interface.

Example
-------

   - [Uncertainty Propagation Tutorial](https://github.com/ALPSCore/ALPSCore/tree/master/tutorials/alea/uncertainty_prop)
