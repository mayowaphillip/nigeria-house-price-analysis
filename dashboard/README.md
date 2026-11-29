# Power BI dashboard

Five pages: Market overview, Location, What drives price, Estimator and model check, Evidence and forecast.

## Files
- `HousePrice.pbix`: the report (add it here after you build it).
- `theme.json`: colour and font theme (View > Themes > Browse for themes).
- `design/dashboard_wireframes.pdf`: page layouts with exact positions on a 1280 x 720 canvas.

## How to open
1. Run `notebooks/house_price_analysis.ipynb`. It creates the `powerbi_exports/` folder (21 CSV files).
2. Open the `.pbix`, then Home > Transform data > Manage parameters, and set `ExportFolder` to the full path of `powerbi_exports\` on your computer (end with a backslash).
3. Click Refresh.

## Data model
One fact table (`fact_listings`, 5,000 rows) with six many-to-one lookup tables (state, location type, property type, condition, size band, price band). Analysis tables (amenity premium, estimator coefficients, forecast, model scores, importance, statistical tests) are stand-alone.

## Key measures
Median Price, Median Price per sqft, Reliable Median Price (n of 30 or more), Urban Premium (x), Pct In Line With Model, Estimated Price (log-linear equation in DAX), and R2 Without/With Geography.
