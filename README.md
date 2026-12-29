
# Airbnb New Zealand Market Analysis

An exploratory analysis of Airbnb listings across New Zealand using Python and Power BI: how price varies by room type, district and group size, who the superhosts are, and how guest demand has changed since 2015.

## Questions answered
1. How does price vary by room type?
2. Which districts are the most expensive?
3. Do superhosts earn better ratings or charge more?
4. How has guest demand changed over time?

## Key findings
- **Entire homes dominate.** They are about 82.6% of listings and have a median nightly price of 330, versus 138 for private rooms and 48 for shared rooms.
- **Queenstown-Lakes is the priciest district**, with a median of 549, about 1.9 times the national median of 293.
- **Price rises with group size**, from a median of 80 for 1 guest to 554 for 8.
- **Superhost status barely matters.** Median rating is 4.92 vs 4.89 and median price is 292.5 vs 293.
- **Demand has grown and is strongly seasonal.** Monthly reviews rose from near zero in 2015 to a peak of about 95,000 in early 2026, with a peak every summer and a collapse in 2020.

## Data
Source: [Inside Airbnb](https://insideairbnb.com/get-the-data/), New Zealand, collected 1 November 2026 (listings, calendar and reviews). Licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). This project is not affiliated with or endorsed by Inside Airbnb. The raw files are not included in this repo.

## Data cleaning
- Loaded 3 tables: 52,655 listings, 3,545,972 reviews and 19,219,077 calendar rows.
- The calendar's `price` and `adjusted_price` are empty in every row, so the calendar was not used for any finding. Prices come from the listings table.
- Dropped 15 columns that are completely empty (for example `host_since`, `license`, `instant_bookable`).
- Converted `price` from text (for example "$1,250.00") to a number. 5,638 listings (10.7%) have no price and are excluded from price analysis.
- No duplicate rows were found.

## Dashboard
A one-page Power BI dashboard (`airbnb_dashboard.pbix`) with a district-by-room-type price matrix, top 10 districts by median price (30+ listings), room type share, median price by room type and by capacity, and monthly review demand.

## Caveats
- Medians are used throughout because a few very expensive listings skew the averages. The maximum price (72,620) is likely a data-entry error and was not removed.
- Prices are as listed, in the local currency.
- Districts are large areas, and the mix of room types differs between them, so a district with more entire homes looks pricier.
- Reviews are a proxy for stays, not a count of bookings. Growth reflects more listings as well as more demand.
- The 2020 drop is consistent with COVID border closures, but this analysis does not test the cause.
- The latest, partial month is excluded from the demand chart.

## How to run
1. Download `listings.csv.gz`, `calendar.csv.gz` and `reviews.csv.gz` for New Zealand (1 November 2026) from the Inside Airbnb link above. Unzip them and put the CSV files next to `AIRBNB_DATA.ipynb`.
2. Install dependencies: `pip install pandas numpy matplotlib jupyter`
3. Run the notebook top to bottom. The calendar is large (about 1 GB in memory), so loading takes a while.
4. The notebook exports `airbnb_clean.csv` and `airbnb_reviews_monthly.csv`, which the dashboard uses.

## Tools
Python (pandas, matplotlib), Power BI.
