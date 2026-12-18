## Project Description

This project is an exploratory data analysis of a logistics dataset containing 2,000 shipment records (9 columns, including dispatch month, delivery status, transport mode, priority, origin zone, delivery time, distance and handling charges). The Jupyter notebook loads the Excel file, checks it for missing values and duplicates, cleans it, and builds four visualisations: a strip plot of distance by delivery status, a scatter plot of distance vs delivery time, a bar chart of median delivery time by transport mode, and a histogram of handling charges.

The aim is to understand what drives delivery performance and cost. Cleaning removed 100 duplicate rows (leaving 1,900) and filled missing values with the median for numeric columns and the mode for categorical ones. The notebook also re-checks the transport-mode comparison on the raw data, because imputation made all modes look identical.

## Key Highlights

- **Data quality:** About 10% of values were missing in five columns, and 100 rows were duplicates.
- **Delivery status:** About 53% of shipments were on time, 28% early and 19% delayed.
- **Transport mix:** Air carries most shipments (1,050), followed by Road (619) and Ship (125).
- **Delivery time:** The average is about 52.6 hours, with a range of roughly 7 to 103 hours.
- **Weak relationships:** Distance has almost no clear effect on delivery time (correlation about −0.15), and handling charges are only weakly related to time (about −0.28).
- **Transport mode:** Median delivery times are close, with Air about 50.5 hrs, Ship about 51.6 hrs and Road about 53.1 hrs, so Air is only slightly faster.
- **Caveat:** Filling missing delivery times with one global median flattens the differences between modes, so imputing within each mode would be better.
