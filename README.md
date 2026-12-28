# Hotel Booking Demand Analysis

Exploratory analysis of 119,390 hotel bookings (Portugal, 2015-2017): cleaning, EDA, visualisation, statistical tests and recommendations.

**[Read the report](reports/REPORT.md)** | **[Open the notebook](notebooks/hotel_booking_analysis.ipynb)**

## Key results
- 37.1% of bookings were cancelled or no-shows
- Cancellation rises with lead time
- "Non Refund" bookings show an implausible 99.4% cancellation rate
- The overall rate falls to 27.5% if exact duplicate rows are removed

![Cancellation by lead time](reports/figures/lead_time.png)

## Structure
```
data/        raw dataset (hotels.csv)
notebooks/   analysis notebook
reports/     written report and figures
```

## Run it
```bash
pip install -r requirements.txt
jupyter notebook notebooks/hotel_booking_analysis.ipynb
```

## Tools
Python, pandas, NumPy, Matplotlib, seaborn, SciPy, Jupyter

## Data source
Antonio, N., de Almeida, A. and Nunes, L. (2019). *Hotel booking demand datasets*. Data in Brief, 22, 41-49. Copy obtained from [TidyTuesday](https://github.com/rfordatascience/tidytuesday/tree/master/data/2020/2020-02-11). The data belongs to its original authors.
