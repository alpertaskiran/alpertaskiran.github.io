---
title: "Bayesian Media Mix Modeling"
date: 2023-04-18T16:57:42+02:00
description: "What 104 weeks of spend and revenue can tell us about channel timing, model fit and budget decisions."
tags: ["bayes", "marketing", "MMM", "modeling","time-series"]
draft: false
math: true
---

Channel 7 accounted for almost 40% of advertising spend. If I had another dollar to invest, would I put it there?

I built a Bayesian media mix model in PyMC to see how far I could get with weekly revenue and spend across seven channels. The most useful finding was how uncertain the timing of a campaign’s effect could be, even when the model fit the overall revenue series reasonably well.

## What the data reveal

The [weekly data](https://github.com/alpertaskiran/bayesian_mmm/blob/main/data/data.csv) cover 104 weeks from August 2020 through August 2022. Two channels account for roughly 68% of spend. The [exploratory notebook](https://github.com/alpertaskiran/bayesian_mmm/blob/main/src/01_exploratory_analysis.ipynb) shows an important difference in how often channels were active.

| Channel | Share of spend | Weeks with zero spend |
| --- | ---: | ---: |
| 7 | 39.94% | 0 |
| 3 | 28.13% | 0 |
| 6 | 7.30% | 39 |

For channels 7 and 3, a complete pause would take us outside the observed spend range. Channel 6 gives us some weeks without spend, but the timing of those pauses could itself reflect expected demand. Past campaigns might also keep generating sales during a pause.

![Weekly revenue and seasonal patterns](/images/mmm/time_series_seasonality.png)

## Separating baseline demand from campaign timing

I modeled weekly revenue as a baseline plus a contribution from each channel. A linear trend captures gradual changes in demand. Fourier terms allow recurring seasonal patterns. With only two annual cycles, I would be cautious about how much variation the model assigns to seasonality.

For each channel, a delayed adstock transformation combines current and past spend. The delay parameter controls when the weight peaks, and decay controls how quickly the weights fall away. Each channel has a nonnegative coefficient, so the model assumes that advertising cannot directly reduce expected revenue.

![PyMC model structure with channel, trend and seasonal components](/images/mmm/model_specification.png)

I scaled revenue and each spend series by their respective maximum absolute values. Comparing raw coefficients across channels would therefore be misleading. A unit of scaled spend represents a different amount of money for each channel.

## How long does a campaign take to show up?

For channel 1, the posterior mean delay was 6.46 weeks. The 94% highest density interval stretched from 1.01 to 10.75 weeks. If I reported only the mean, a marketer might reasonably conclude that week six was the right time to evaluate a campaign. The interval gives me little confidence in that recommendation.

Channel 6 had a narrower interval of 0.16 to 2.25 weeks. I would use that difference to plan follow-up measurement and check whether the timing holds across campaigns.

## Checking the model against unusual weeks

Before fitting, I simulated revenue from the priors to inspect the range of outcomes allowed by the model.

![Prior predictive draws for scaled revenue](/images/mmm/prior_predictive.png)

After fitting, I compared simulated revenue with the observed series. Some extreme weeks were difficult to capture. I wanted to know how much the choice of observation model mattered.

![Posterior predictive distribution compared with observed weekly revenue](/images/mmm/posterior_predictive.png)

A Student-t likelihood allows more extreme deviations around expected revenue than a Normal likelihood. I compared the two fits using approximate leave-one-out cross-validation in ArviZ. Higher expected log predictive density (ELPD) indicates better predictive performance on this measure.

| Likelihood | ELPD | Diagnostic warning |
| --- | ---: | --- |
| Student-t | 112.48 | No |
| Normal | 97.47 | Yes |

The Student-t model led by 15.02 points, with an estimated standard error of 5.66 for the difference. The Normal fit triggered a leave-one-out diagnostic warning. I would inspect influential weeks and refit the affected folds before relying on the size of that gap.

Leaving out a single week still lets the model see later observations. To evaluate forecasting, I would train on progressively longer windows and score each fit on the weeks immediately ahead.

## Where I would put the next dollar

I would hold off on reallocating budget from these results alone. A large channel can account for a large share of modeled revenue simply because it receives more spend. This model assumes a linear response after adstock, so it cannot estimate where a channel starts to saturate.

My next step would be a controlled change in spend for a high-volume channel such as channel 7. I would compare incremental revenue across matched markets, allow time for carryover, and check whether the model predicts the observed lift. That would give the team evidence about the return on a specific budget change.

[Open the modeling notebook and saved results](https://github.com/alpertaskiran/bayesian_mmm/blob/main/src/02_bayesian_media_mix.ipynb) · [Inspect the PyMC implementation](https://github.com/alpertaskiran/bayesian_mmm/blob/main/src/models.py)

## References


1) [Jin, Yuxue, et al. “Bayesian methods for media mix modeling with carryover and shape effects.” (2017)](https://research.google/pubs/pub46001/)

2) [Gelman, Andrew, et al. “Bayesian Workflow.” ArXiv.org, 3 Nov. 2020](https://arxiv.org/abs/2011.01808)

3) [PyMC-Marketing](https://github.com/pymc-labs/pymc-marketing)

4) Media effect estimation with pymc: Adstock, saturation & diminishing returns. Dr. Juan Camilo Orduz. (2022, February 11). Retrieved April 17, 2023, from [https://juanitorduz.github.io/pymc_mmm/](https://juanitorduz.github.io/pymc_mmm/)
