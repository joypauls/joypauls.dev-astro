---
author: Joy Paulsen
pubDatetime: 2026-09-16T19:00:00Z
title: An Overview of Bootstrap Resampling
slug: bootstrap-overview
featured: true
draft: true
tags:
  - statistics
  - math
  - Python
description:
  Intuition behind bootstrap resampling and some mathematical details
---


## Introduction

Bootstrap resampling is a computational technique that allows us to understand the variability and uncertainty of statistical estimates by making use of limited information from a single sample. It is usually straightforward to calculate a point estimate of a statistic $\hat{\theta}$ from a dataset. In some cases, like the mean, we also have analytical formulas for the standard error and confidence intervals that tell us about the variability of the estimate because the sampling distribution for the mean, the t-distribution, is well understood. However, for other statistics, the sampling distribution is often unknown or difficult to derive analytically. That makes it challenging to quantify the uncertainty behind $\hat{\theta}$ without making strong parametric assumptions that may not hold in practice. The bootstrap method provides a computational approach to estimate this uncertainty by approximating the sampling distribution through resampling. It can seem a little too good to be true at first, but it's actually a powerful and widely used technique in statistics and machine learning.

## The Bootstrap Algorithm

While there are many variations of the bootstrap method, the general process involves the following steps:

1. **Resample**: Draw a random sample of the same size as the original dataset with replacement.
2. **Calculate Statistic**: Compute the statistic of interest (e.g. mean, median, standard deviation) from the resampled data.
3. **Repeat**: Repeat steps 1 and 2 a large number of times (e.g. 1000 or more).
4. **Analyze Results**: Use the distribution of the calculated statistics to estimate the sampling distribution and calculate confidence intervals.


## Why It Works

### The Empirical Distribution

The bootstrap method works because it approximates the sampling distribution of the statistic by using the empirical distribution of the data. By repeatedly resampling from the original dataset, we can estimate the variability and uncertainty of the statistic without making strong parametric assumptions about the underlying population distribution.

In mathematical terms, the empirical distribution function $\hat{F}_n(x)$ is defined as:

$$
\hat{F}_n(x) = \frac{1}{n}\sum_{i=1}^{n} I(X_i \leq x)
$$

All this is really saying is that the empirical distribution function is the proportion of observations that are less than or equal to a given value $x$. This is the empirical, or observed, version of the cumulative distribution function.

What does this have to do with bootstrapping? Well, the bootstrap method uses this empirical distribution function to approximate the true population. By resampling from the original dataset with replacement, we are essentially drawing from this empirical distribution function.

### Basic Confidence Intervals

By repeating this process many times, we can build up an approximate sampling distribution for our statistic. Critically, this gives us a sense of the variability and uncertainty in our estimate so that we can calculate confidence intervals. For example, a 90% confidence interval can be constructed by taking the 5th and 95th percentiles of the estimates we get from the bootstrap samples $\hat{\theta}^*_1, \ldots, \hat{\theta}^*_B$:

$$
CI = [\hat{\theta}^*_{0.05}, \hat{\theta}^*_{0.95}]
$$

Note that this approach is *nonparametric*; it doesn't require any assumptions about the underlying distribution of the data, we are just using our newly generated samples. There are more sophisticated methods for calculating confidence intervals, but that's the core idea.

### Asymptotic Justification

The argument for why the bootstrap method works centers on the **Glivenko-Cantelli theorem**, which says that the empirical distribution function converges uniformly to the true distribution function as the sample size increases. This means that as our original sample gets larger, $\hat{F}_n$ becomes a better approximation of $F$.

$$
\hat{F}_n \approx F \quad \text{(as } n \to \infty\text{)}
$$

There are really two gaps at play: the gap between our sample and the true population shown above, and the gap between a bootstrap resample and our sample.

We can never measure the first gap directly, because we don't know the true population. The core assumption behind the whole method is that our sample is a reasonably faithful representation of the population. If it isn't, our estimates inherit that bias no matter what we do afterward. Glivenko-Cantelli is what makes this assumption reasonable once $n$ is large by guaranteeing that $\hat{F}_n$ converges to $F$, so a big enough sample really does end up looking like the population.

The second gap is different since we can measure it directly, as many times as we like, just by resampling.

Then, if the sample is a good stand-in for the population, then resampling from the sample should behave a lot like sampling from the population would. In other words, the wiggle we see in $\hat\theta^*$ as we resample is a good proxy for the wiggle $\hat\theta$ itself has around the true $\theta$. That's the second gap, made concrete.

$$
\hat{\theta}^* - \hat{\theta} \;\approx\; \hat{\theta} - \theta
$$

It's worth being precise about which "sample size" is doing the work here. There are two different things happening: our original sample of size $n$ is what determines how close $\hat{F}_n$ is to $F$, per Glivenko-Cantelli:

$$
\hat{F}_n \xrightarrow{n \to \infty} F
$$

The number of bootstrap resamples $B$ (`n_resamples` in the code below) is a separate, purely computational choice. Drawing $B$ resamples from $\hat{F}_n$ only approximates the *ideal* bootstrap distribution $\hat{G}_n$ we'd get from resampling infinitely many times, not the true distribution $G$.

$$
\underbrace{\text{empirical dist. of } \hat{\theta}^*_1, \dots, \hat{\theta}^*_B}_{\text{what we compute}} \;\xrightarrow{B \to \infty}\; \underbrace{\hat{G}_n}_{\text{best approximation given } \hat{F}_n}
$$

Increasing $B$ smooths out this simulation noise, but it can't make $\hat{F}_n$ any closer to $F$, since $\hat{G}_n$ is entirely determined by the data we already have. If our original sample is small or unrepresentative, no amount of resampling will fix that. In short, $B$ buys you precision about $\hat{G}_n$, but only $n$ buys you accuracy about $G$.

## Implementation

It is very quick to set this up with `numpy`. Below is an example of using the method to estimate a 90% confidence interval for the median of a sample from a normal distribution:

```python
import numpy as np

# original sample
data = np.random.normal(0, 1, 100)

# boostrap method
def bootstrap_ci(data, stat_func, n_resamples=10000, confidence=0.90):
    n = len(data)
    bootstrap_stats = np.empty(n_resamples)
    
    # generate bootstrap samples
    for i in range(n_resamples):
        # resample with replacement
        bootstrap_sample = np.random.choice(data, size=n, replace=True)
        bootstrap_stats[i] = stat_func(bootstrap_sample)
    
    # calculate confidence interval
    alpha = 1 - confidence
    ci_lower = np.percentile(bootstrap_stats, (alpha / 2) * 100)
    ci_upper = np.percentile(bootstrap_stats, (1 - alpha / 2) * 100)
    
    return ci_lower, ci_upper

# example: 90% confidence interval for median
ci_lower, ci_upper = bootstrap_ci(data, np.median)
print(f"90% CI: [{ci_lower:.3f}, {ci_upper:.3f}]")
```

You also don't need to write this yourself, thankfully, since `scipy.stats.bootstrap` provides a battle-tested implementation:

```python
from scipy.stats import bootstrap

ci = bootstrap((data,), np.mean, n_resamples=10000, confidence_level=0.90)
print(f"90% CI: [{ci.confidence_interval.low:.3f}, {ci.confidence_interval.high:.3f}]")
```


## Variations

The method above is the simplest version, called the "percentile bootstrap", but real-world implementations rarely stop there.

### BCa Bootstrap

This builds in bias correction and adds an "acceleration" term, which accounts for the fact that the standard error of $\hat{\theta}$ can itself change across the range of the distribution. It generally gives better coverage than the plain percentile method and is widely used in practice (`scipy.stats.bootstrap` does it by default).

### Paired Bootstrap

When we have paired data, such as $(x_i, y_i)$ observations in a regression, it's important to resample the pairs together to preserve the relationship between them rather than resampling each variable independently.

### Block Bootstrap

Used for time series or other dependent data, where resampling individual points independently would destroy the correlation between neighboring observations. Instead, contiguous blocks of the data are resampled to preserve that local structure.

---

The primary reference used for this piece is *Computational Statistics* by Geof Givens and Jennifer Hoeting. If you're curious to go back in time to the original source, check out Efron's 1979 paper "Bootstrap Methods: Another Look at the Jackknife". To start using it yourself, I'd suggest starting with `scipy.stats.bootstrap` [documentation](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.bootstrap.html).

A few other great resources:
- [StatQuest Video](https://youtu.be/Xz0x-8-cgaQ?si=f2zWYQNPf6NWbMMr)
- [CASRAI Guide](https://casrai.org/guides/bootstrapping-statistics)








