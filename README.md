# Bike Sharing Time Series Exploration

Loading, cleaning, resampling and visualizing hourly bike rentals in Washington, D.C. (2011–2012) with pandas.

Time Series Analysis, Assignment 1, Astana IT University.
Author: Nurkeldi Samuratov (BDA-2404).

## Goal

Understand the structure of the series before forecasting demand for the next 24 hours, to help plan bike availability and rebalancing.

## Repository structure

```
├── Assignment_1.ipynb   # analysis
├── requirements.txt     # dependencies
├── data/
│   └── hour.csv         # raw data, never modified
└── README.md
```

## How to run

Requires Python 3.10+.

```bash
pip install -r requirements.txt
jupyter notebook Assignment_1.ipynb
```

Run all cells from top to bottom. The random seed is 42. If `data/hour.csv` is missing, the notebook downloads it from UCI.

## Contents

1. Data loading
2. Datetime index, duplicates and gaps
3. Missing value methods
4. Resampling
5. Rolling mean and standard deviation
6. Visualization
7. Additive or multiplicative model
8. Conclusion

## Key results

- 165 of 17,544 hours are missing (0.94%), and there are no duplicate timestamps.
- The series has an upward trend and daily, weekly and yearly seasonality.
- Monthly standard deviation follows the mean (r = 0.99), so a multiplicative model fits. After a log transform, r = -0.15.

| Filling method | MAE | Uses future data |
|---|---|---|
| Zero | 179.8 | No |
| Forward fill | 68.3 | No |
| Time interpolation | 36.2 | Yes |
| Same hour last week | 48.8 | No |

The same hour last week was chosen because it has the lowest error among methods that use only past values.

## Limitations

- The fill test hides isolated hours only, not long outages.
- Filled values during Hurricane Sandy (October 2012) overstate demand.

## Data

Fanaee-T, H. (2013). *Bike Sharing* [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5W894. Licensed under CC BY 4.0.

The included copy of `hour.csv` comes from [Udacity's GitHub repository](https://github.com/udacity/deep-learning-v2-pytorch/tree/master/project-bikesharing/Bike-Sharing-Dataset).

## AI disclosure

The code, analysis and documentation were drafted with the help of Claude (Anthropic).
