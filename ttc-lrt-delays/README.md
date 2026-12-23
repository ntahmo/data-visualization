# Toronto LRT delays

How do recorded delays vary by time of day, day of week and direction of travel? This project was originally developed during the University of Toronto Data Sciences Institute's Data Visualization module.

## Visualizations

| Figure | Approach | Code |
| --- | --- | --- |
| [Hourly delays](figures/hourly-delays.png) | Python: pandas, NumPy and Matplotlib; hourly means with separate weekday and weekend panels and a shared y-axis | [Notebook](python/hourly-delays.ipynb) |
| [Delays by direction](figures/delays-by-direction.png) | R: tidyverse, lubridate and ggplot2; grouped means by morning/afternoon and direction, faceted by weekday/weekend with a Viridis palette | [R script](r/delays-by-direction.R) |

In this dataset, the largest hourly mean delay is at 10 a.m. on weekdays (42.7 minutes) and 7 p.m. on weekends (37.0 minutes). Eastbound weekend morning records have a higher average delay than eastbound weekend afternoon records; the reverse is observed on weekdays.

These are descriptive averages of recorded incidents, not delays averaged over all trips. The data cover a short period, some groups have few observations, and zero-minute delay records are retained. Records missing direction are excluded from the direction-based analysis. These results should not be interpreted as evidence of the likelihood of experiencing a delay.

## Data and reproducibility

The [included CSV](data/TTC%20LRT%20Delays.csv) is the original snapshot used for this project: 350 records from December 7–31, 2025, all on the Finch West line. The published dataset is updated over time.

- **Source:** Toronto Transit Commission, [TTC LRT Delay Data](https://open.toronto.ca/dataset/ttc-lrt-delay-data/), City of Toronto Open Data Portal.
- Contains information licensed under the [Open Government Licence – Toronto](https://www.toronto.ca/city-government/data-research-maps/open-data/open-data-licence/).

From the repository root, run:

```bash
cd ttc-lrt-delays
python -m pip install -r python/requirements.txt
```

Open `python/hourly-delays.ipynb` in Jupyter and execute all cells. To reproduce the R visualization, install `tidyverse`, `lubridate` and `viridis` in R, then run from the project directory:

```bash
Rscript r/delays-by-direction.R
```

Both workflows export their figures to `figures/`. The original submitted figures are included.
