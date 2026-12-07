# Hotel Booking Demand — Exploratory Data Analysis (EDA)

## Overview
An end-to-end data cleaning and exploratory data analysis project using Python and Pandas on the **Hotel Booking Demand** dataset to explore booking volume, seasonal patterns, guest origins, and cancellation behavior.

## Tools & Stack
- **Python**, **Pandas**, **Matplotlib**, **Seaborn**
- **Google Colab**

## Data Cleaning Summary
- Dropped the `company` column due to high missingness.
- Filled missing values in `children` with `0`, and `agent` and `country` with `"unknown"`.
- Removed duplicate rows and reset the DataFrame index (`reset_index(drop=True)`).
- Final cleaned dataset: **87,389 rows** and **31 columns**, with **0 duplicates** and **0 missing values**.

## Key Findings
- **Hotel Distribution & Cancellations:** Out of 87,389 bookings, **City Hotel** accounts for 53,426 bookings and **Resort Hotel** for 33,963. The overall cancellation rate is **27.49%**, higher in **City Hotel** (**30.04%**) than in **Resort Hotel** (**23.48%**).
- **Top Guest Countries:** **Portugal (`PRT`)** leads with 27,449 bookings, followed by **United Kingdom (`GBR`)** (10,432) and **France (`FRA`)** (8,837).
- **Seasonality:** Bookings peak in **August** (11,257) and **July** (10,056), while **January** records the lowest volume (4,693). Monthly cancellation rates are also highest in **August** (32.18%) and **July** (31.80%), and lowest in **November** (21.11%).
- **Lead Time Impact:** Canceled bookings have a higher average lead time (**105.7 days**) than non-canceled bookings (**70.1 days**), indicating that bookings made further in advance are more prone to cancellation.
