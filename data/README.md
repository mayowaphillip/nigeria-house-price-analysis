# Data

Place the raw file here: `data/raw/nigeria_real_estate_dataset.csv` (5,000 rows, 18 columns).
The raw CSV is git-ignored on purpose. **Check the data licence before committing it** (see Source below).

## Source
TODO: add the dataset name, link and licence here, and credit the original author.

## Columns
| Column | Type | Meaning |
|---|---|---|
| state | text | One of 36 states or FCT-Abuja |
| location_type | text | Urban, Semi-Urban or Rural |
| property_type | text | Flat/Apartment, Detached House, Semi-Detached, Terrace, Mini-Flat, Bungalow |
| bedrooms, bathrooms | integer | Room counts |
| size_sqft | integer | Floor area in square feet |
| year_built | integer | Year of construction (not a sale date) |
| condition | text | Poor, Fair, Good, Excellent, New |
| parking_spaces | integer | 0 to 4 |
| borehole_water, prepaid_meter, generator_backup, security_post, swimming_pool, gym, gated_estate | 0/1 | Amenity flags |
| price_naira | number | Price in naira (target variable) |
| annual_rent_naira | number | Annual rent. Derived from price (r = 0.985): never use as a predictor |

## Known data issues
- 45 prices equal the minimum (N500,000) and 402 rents equal N200,000: probably clipped values.
- Four states have fewer than 30 listings.
