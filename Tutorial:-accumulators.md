# How to use accumulators

Accumulators are used to collect data at each Monte Carlo step and producing a statistically meaningful results. Each accumulator provides the mean of the collected data together with an error. There is a tradeoff between memory consumption and functionality/data quality provided by the different type of accumulators. One has to be aware of such tradeoff to make an appropriate choice.

## Accumulator types

There are four types of accumulators. Each accumulator provides all the functionality of the one that follows.
* **Full binning** - Provides correct error estimation even in case of correlated samples along Monte Carlo steps. Allows correct mean and error estimation during post-processing calculations of functions of different accumulator using the jackknife re-sampling technique. This is the most expensive option, and should only be used if jackknife re-sampling is necessary.
* **Log binning** - Provides correct error estimation even in case of correlated samples along Monte Carlo steps. It does so by calculating the averages and errors using different bin sizes across Monte Carlo steps. This reduces the influence of the auto-correlation toward the calculation of the error. This is the safest choice. It should be your first choice.
* **No binning** 