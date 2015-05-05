# How to use accumulators

Accumulators are used to collect data at each Monte Carlo step and producing a statistically meaningful results. Each accumulator provides the mean of the collected data together with an error. There is a tradeoff between memory consumption and functionality/data quality provided by the different type of accumulators. One has to be aware of such tradeoff to make an appropriate choice.

## Accumulator types

There are four types of accumulators. Each accumulator provides all the functionality of the one that follows.
* **Full binning** - Provides correct error estimation even in case of correlated samples along Monte Carlo steps. Allows correct mean and error estimation during post-processing calculations of functions of different accumulator using the jackknife re-sampling technique. This is the most expensive option, and should only be used if jackknife re-sampling is necessary. It is the most memory expensive accumulator.
* **Log binning** - Provides correct error estimation even in case of correlated samples along Monte Carlo steps. It does so by calculating the averages and errors using different bin sizes across Monte Carlo steps. This reduces the influence of the auto-correlation toward the calculation of the error. This is the safest choice. It should be your first choice.
* **No binning** - Provides correct error estimation *only* in case of uncorrelated samples along Monte Carlo steps. It uses less memory then log binning.
* **Mean** - Provides only the mean value without any error estimation. This is the least expensive accumulator.

## How to choose

* The default choice should be log binning, as it provides the most common and safest option.
* If post-processing calculation are required, full binning should be chosen.
* If memory becomes a problem, and if the samples are uncorrelated enough, one should switch to no binning. If the samples are not uncorrelated, use log binning to determine how many MC steps it takes to lose the correlation; then use no binning while adding data only once every that may steps.

## Examples

* [[Comparing different accumulators|https://github.com/ALPSCore/ALPSCore/blob/master/tutorials/accumulators/compare_accumulators/main.cpp#L20]] - This examples shows how the same data looks when collected with different accumulators. The data produced is auto-correlated, so the no binning will result in an incorrect error estimation.
* [[Saving/restoring accumulators from hdf5|https://github.com/ALPSCore/ALPSCore/blob/master/tutorials/accumulators/hdf5_accumulators/main.cpp#L21]] - This examples shows how the save and restore accumulators using hdf5. This is particularly useful when resuming a simulation that was previously stopped.