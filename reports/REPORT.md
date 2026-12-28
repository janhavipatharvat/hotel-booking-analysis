# Hotel Booking Demand: Analysis Report

## Summary
Of 119,208 cleaned bookings from a city hotel and a resort hotel in Portugal, **37.1% were cancelled or no-shows** (City 41.8%, Resort 27.8%). Cancellation rises with lead time. "Non Refund" bookings show a 99.4% cancellation rate, which should be audited before it informs any decision.

## 1. Objectives
1. How do demand and price vary over the year and between hotels?
2. Which bookings are most likely to be cancelled?
3. What could the hotels do about it?

## 2. Data
Source: Antonio, de Almeida and Nunes (2019), *Hotel booking demand datasets*, Data in Brief 22, 41-49, as published by TidyTuesday. Raw size: 119,390 rows, 32 columns. Arrivals: July 2015 to August 2017.

## 3. Data preparation
| Issue | Rows | Treatment |
|---|---|---|
| Missing `children` | 4 | set to 0 |
| Missing `country` | 488 | set to "Unknown" |
| Missing `agent` / `company` | 16,340 / 112,593 | set to 0 (none), stored as category |
| Meal "Undefined" | 1,169 | merged with "SC" (no meal) |
| No guests | 180 | removed |
| Negative or >1,000 nightly rate | 2 | removed |
| Exact duplicates (in raw data) | 31,994 | kept; tested in section 6 |

Duplicates were kept because there is no booking ID, so they may be separate rooms in block bookings. Other outliers were kept as plausible values.

![Outliers](figures/outliers.png)

## 4. Findings

### 4.1 Seasonality
The resort's average nightly rate for completed stays is about 3.7 times higher in August than in January. The city hotel's rate varies much less.

![Seasonality](figures/seasonality.png)

### 4.2 Lead time
Longer lead times go with more cancellation in both hotels.

![Lead time](figures/lead_time.png)

### 4.3 Booking characteristics
Groups (61%) cancel more than online travel agents (37%) and direct bookings (15%). Bookings with no special requests cancel at 48%. The Groups figure depends heavily on duplicates (section 6).

![Cancellation factors](figures/cancellation_factors.png)

### 4.4 Correlations and tests
Deposit type (Cramer's V 0.48) and lead time band (0.32) have the strongest associations with cancellation. Price differs very little between cancelled and kept bookings. Parking and room-change fields are probably affected by check-in and should not be used as predictors.

![Correlations](figures/correlations.png)

## 5. Recommendations
1. Audit how Non Refund bookings are paid and recorded.
2. Reconfirm long-lead bookings, for example 90 and 30 days before arrival.
3. Trial small deposits or tiered terms for long-lead bookings, tracking net revenue.
4. Encourage direct booking with a modest perk, comparing net revenue after costs.
5. Offer off-season packages at the resort and protect summer pricing.
6. Add a unique booking ID and record cancellation reasons.

## 6. Sensitivity to duplicates
| Cancellation rate | All rows | Duplicates removed |
|---|---|---|
| Overall | 37.1% | 27.5% |
| City / Resort | 41.8% / 27.8% | 30.1% / 23.5% |
| Lead time over 180 days | 57.0% | 39.7% |
| Groups | 61.1% | 27.1% |
| Non Refund | 99.4% | 94.7% |

## 7. Limitations
Two hotels in one country, before the pandemic. No capacity data, so occupancy cannot be calculated. The results are associations, not proof of cause.
