# Monte Carlo backend

By default pyees propagates uncertainties to first order with derivatives. For large relative uncertainties or strongly nonlinear functions this can be inaccurate. The Monte Carlo backend propagates random samples through the calculation instead.

```
pyees.setBackend(backend: str = 'analytical', n: int = 10000, seed: int | None = None)
pyees.getBackend()
```

 - `backend`: `'analytical'` (default) or `'montecarlo'`
 - `n`: the number of samples. The memory use scales with the number of variables times `n`.
 - `seed`: seed of the random number generator, for reproducible results.

## Example

```python
import pyees
from pyees import variable

x = variable(10, 'm', 2)

print(x**2)                       # 100 +/- 40  (first order)

pyees.setBackend('montecarlo', n=100000, seed=1)
print(x**2)                       # 100 +/- 40, the std of the samples is sqrt(1600 + 32) = 40.4

pyees.setBackend('analytical')    # back to the default
```

## What is reported
 - The value of a result is the nominal value, exactly as with the analytical backend.
 - The uncertainty of a result is the standard deviation of its samples.

## What is supported
Samples are propagated through `+`, `-`, `*`, `/`, `**`, `log`, `log10`, `sin`, `cos`, `tan`, `abs`, `min`, `max` and `mean`, for both scalar and array variables. Unit conversions, including the logarithmic units, are applied to the samples.

Variables with a covariance (including the coefficients of a fit) are sampled jointly, so correlations are preserved. Therefore covariances have to be added **before** the variables are used in calculations.

Variables are sampled the first time they are used. Variables without uncertainty are not sampled, so the cost of the backend is only paid where there is an uncertainty.

## Limitations
 - `solve`, `prop` and the coefficients of fits are not re-sampled. Their uncertainties are still derived from first-order sensitivities, which are applied to the samples of their inputs.
 - `getUncertaintyContributors` is still first-order.
 - Changing the backend or the number of samples discards all existing samples.
