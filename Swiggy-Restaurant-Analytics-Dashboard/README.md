# Swiggy Restaurant Analytics Dashboard

An end-to-end data analysis project using **MySQL** and **Power BI** to explore restaurant distribution, menu pricing, food categories, ratings, and Veg vs Non-Veg trends.

## Project overview

The dashboard contains three report pages:

1. **Overview** — restaurant count, state and city coverage, average rating, average food price, geographic distribution, and monthly restaurant trend.
2. **Restaurants Analysis** — state, city and restaurant filters; restaurant distribution; top cities and locations.
3. **Price Analysis** — average, highest, lowest and median prices; price distribution; category pricing; Veg vs Non-Veg price share; and price-rating analysis.

## Tools used

- MySQL — data loading, querying, aggregation and analysis
- Microsoft Power BI — data modelling, measures, interactive filters and visualisations
- CSV dataset — source data

## Dataset

The working dataset contains 197,430 records, as reported during project development. The source CSV is not included in this repository. Please ensure you have permission to redistribute the dataset before publishing it.

## Repository contents

- `SQL/swiggy_analysis_queries.sql` — SQL table creation, data loading and analysis queries
- `README.md` — project documentation

The Power BI report (`.pbix`) and dashboard screenshots should be added to this project folder. The screenshots are useful for previewing the report on GitHub and LinkedIn.

## Key analysis

- Restaurant counts by state and city
- Top cities and restaurant locations
- Monthly, daily and weekly listing trends
- Veg vs Non-Veg record and price comparison
- Average food price by category
- Most expensive dishes and categories
- Restaurant rating analysis
- Quarterly price and rating analysis

## How to use

1. Open MySQL Workbench.
2. Run the SQL script after updating the CSV file path and confirming the database name.
3. Connect Power BI Desktop to the cleaned/imported dataset.
4. Open the Power BI report file once it has been added to this repository.

## Notes

- SQL counts based on restaurant names are distinct-name counts, not necessarily unique business IDs.
- Rating and price insights are descriptive analyses of the supplied dataset and should not be interpreted as business performance guarantees.
