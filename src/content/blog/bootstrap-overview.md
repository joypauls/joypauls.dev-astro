---
author: Joy Paulsen
pubDatetime: 2026-09-16T19:00:00Z
title: An Overview of Bootstrap Resampling
slug: bootstrap-overview
featured: true
draft: false
tags:
  - statistics
  - math
  - Python
description:
  Different resampling techniques for estimating confidence intervals
---


## Introduction

Bootstrap resampling is a computational technique that allows us to estimate the sampling distribution of a statistic by repeatedly sampling from the original dataset with replacement. This technique is particularly useful when we don't have access to the true population distribution or when the theoretical distribution is unknown.

## The Bootstrap Process

The bootstrap process involves the following steps:

1. **Resample**: Draw a random sample of the same size as the original dataset with replacement.
2. **Calculate Statistic**: Compute the statistic of interest (e.g., mean, median, standard deviation) from the resampled data.
3. **Repeat**: Repeat steps 1 and 2 a large number of times (e.g., 1000 or more).
4. **Analyze Results**: Use the distribution of the calculated statistics to estimate the sampling distribution and calculate confidence intervals.

## Why It Works

### The Empirical Distribution

The bootstrap method works because it approximates the sampling distribution of the statistic by using the empirical distribution of the data. By repeatedly resampling from the original dataset, we can estimate the variability and uncertainty of the statistic without making strong parametric assumptions about the underlying population distribution.

In mathematical terms, the empirical distribution function $\hat{F}_n(x)$ is defined as:

$$
\hat{F}_n(x) = \frac{1}{n}\sum_{i=1}^{n} I(X_i \leq x)
$$

All this is really saying is that the empirical distribution function is the proportion of observations that are less than or equal to a given value $x$. This is the empirical, or observed, version of the cumulative distribution function.

What does this have to do with bootstrapping? Well, the bootstrap method uses this empirical distribution function to approximate the true population. By resampling from the original dataset with replacement, we are essentially drawing from this empirical distribution function. Repeated draws from this empirical distribution function allow us to estimate the sampling distribution of the statistic. Because this sample is all the information we have about the population, this is as close as we can get to obtaining additional samples.

### Confidence Intervals

By repeating this process many times, we can build up an empirical sampling distribution for our statistic. This empirical distribution gives us a sense of the variability and uncertainty in our estimate, which is the core idea. From this distribution, we can calculate confidence intervals for our statistic. For example, a 90% confidence interval can be estimated by taking the 5th and 95th percentiles of the bootstrap distribution. Note that this is **nonparametric**; it does not require any assumptions about the underlying distribution of the data, we are just using our new "samples" we generated.

$$
CI = [\hat{\theta}_{0.05}, \hat{\theta}_{0.95}]
$$

### Asymptotic Justification

The bootstrap method is justified by the **Glivenko-Cantelli theorem**, which says that the empirical distribution function converges uniformly to the true distribution function as the sample size increases. This means that as we increase the number of bootstrap samples, our estimate of the sampling distribution becomes more accurate. The mathematical argument goes like this:

The intuition is about two "gaps": the gap between our sample and the true population, and the gap between a bootstrap resample and our sample. We can never observe the first gap directly, since we don't know the true population. But we can observe the second gap as many times as we like, just by resampling. Glivenko-Cantelli tells us that once $n$ is reasonably large, our sample $\hat{F}_n$ looks a lot like the true population $F$:

$$
\hat{F}_n \approx F
$$

If the sample is a good stand-in for the population, then resampling from the sample should behave a lot like sampling from the population would. In other words, the wiggle we see in $\hat\theta^*$ as we resample is a good proxy for the wiggle $\hat\theta$ itself has around the true $\theta$:

$$
\hat{\theta}^* - \hat{\theta} \;\approx\; \hat{\theta} - \theta
$$

That's the whole trick: we substitute a gap we can measure (by resampling) for a gap we can't (because we don't know $\theta$), and Glivenko-Cantelli is what makes that substitution reasonable as $n$ grows.

## Basic Implementation

It is very quick to set this up with `numpy`. Below is an example of using the method to estimate a 90% confidence interval for the mean of a normal distribution:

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
    
    return ci_lower, ci_upper, bootstrap_stats

# example: 90% confidence interval for mean
ci_lower, ci_upper, stats = bootstrap_ci(data, np.mean)
print(f"90% CI for mean: [{ci_lower:.3f}, {ci_upper:.3f}]")
```









