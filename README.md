# Airbnb NYC Open Data: Data Cleaning with pandas

A data cleaning project on a raw Airbnb listings dataset for New York City (~102k listings). The goal was to turn messy raw data (text-formatted prices, typos, duplicates, impossible values, missing data) into a clean, analysis-ready table, with a stated reason for every decision.

**Tools:** Python, pandas, Jupyter Notebook

## At a glance

| | Raw | Cleaned |
|---|---|---|
| Rows | 102,599 | 102,058 |
| Columns | 26 | 20 |
| Duplicate rows | 541 | 0 |
| `price` / `service fee` type | text (`"$1,056"`) | integer |
| Borough labels | 7 (incl. 2 typos) | 5 |

## Dataset

- **Source:** Kaggle, *Airbnb Open Data* (NYC listings)
- **Content:** listing name, host details, borough and neighbourhood, coordinates, room type, price, service fee, minimum nights, review counts, availability and more
- **Raw file:** `Airbnb_Open_Data.csv`

## Cleaning steps and reasoning

### 1. Dropped unhelpful columns (26 to 20)

| Column | Why dropped |
|---|---|
| `license` | only 2 non-null values out of 102,599 |
| `house_rules` | ~51% missing, free text not useful for analysis |
| `last review`, `reviews per month` | ~15% missing (listings with no reviews), and `number of reviews` already covers this |
| `country`, `country code` | the dataset is NYC-only, so these carry no information |

### 2. Fixed data types
- Converted count-like columns (`construction year`, `minimum nights`, `number of reviews`, `review rate number`, `availability 365`, `calculated host listings count`) from float to nullable integer (`Int64`), since these are whole numbers that still contain missing values.
- Converted `price` and `service fee` from text like `"$1,056"` to integers by removing `$` and `,`, then using `pd.to_numeric`.

### 3. Standardized names and categories
- Renamed columns to a consistent lowercase style (e.g. `neighbourhood group` to `boroughs`, `NAME` to `name`).
- `host identity verified`: relabelled `unconfirmed` as `not verified`, which is clearer next to `verified`.
- `boroughs`: fixed typos `brookln` to `Brooklyn` and `manhatan` to `Manhattan`.
- Stripped leading and trailing whitespace in `name`, `host name`, `neighbourhood`, `boroughs`.

### 4. Removed duplicates
- Removed **541** exact duplicate rows. Afterwards, `assert df["id"].is_unique` confirms that each listing appears once.

### 5. Filled missing boroughs by lookup
- 28 listings had a neighbourhood but no borough. Each neighbourhood maps to exactly one borough, so I built a `neighbourhood to borough` lookup and used it to fill the gaps. This is a lookup of known information, not a guess.
- This step runs **after** the typo fix, so typos don't pollute the lookup.

### 6. Price and service fee
- The two columns are almost perfectly correlated (**0.99999**), and `service fee / price` is about **0.20** for every row (range 0.192 to 0.208, the spread being rounding). So the service fee is 20% of the price.
- Used this relationship to recover missing values:
  - price missing, fee present: `price = fee / 0.2`
  - fee missing, price present: `fee = price * 0.2`
- Where both were missing, filled `price` with the median (625) and derived the fee from it.
- Median is used because it isn't distorted by extreme values.

### 7. Instant bookable
- Converted from `True`/`False` (plus missing) to `1`/`0`.

### 8. Domain-rule checks
Values that are impossible in real life were set to missing instead of being kept:
- `minimum nights`: must be at least 1, and over 365 isn't a realistic minimum stay.
- `availability 365`: a year has 365 days, so valid values are 0 to 365.

### 9. Imputed minimum nights
- Filled missing values with the **median within each borough and room type**, because typical stays differ by group (e.g. Manhattan hotel rooms: 1 night, Brooklyn entire homes: 3 nights).
- Any remaining gaps use the overall median.

### 10. Validation
After cleaning, I checked that:
- IDs are unique
- `service fee / price` stays around 0.2 for all rows
- Numeric ranges are sensible:

| Column | Min | Max |
|---|---|---|
| price | 50 | 1,200 |
| service fee | 10 | 240 |
| minimum nights | 1 | 365 |
| availability 365 | 0 | 365 |
| review rate number | 1 | 5 |
| construction year | 2003 | 2022 |
| lat / long | 40.50 / -74.25 | 40.92 / -73.71 |

## Missing values left in the data

Some gaps were deliberately **not** filled, because guessing would invent information:

| Column | Missing | Reason left as is |
|---|---|---|
| `availability 365` | 3,633 | mostly out-of-range values set to missing; no reliable way to infer availability |
| `host identity verified` | 289 | can't infer whether a host is verified |
| `review rate number`, `calculated host listings count` | 319 each | no basis to estimate |
| `host name` | 404 | identifier text |
| `name` | 250 | free text |
| `construction year` | 214 | can't infer |
| `number of reviews` | 183 | can't infer |
| `cancellation policy` | 76 | categorical, no strong predictor |
| `neighbourhood` | 16 | few rows |
| `lat`, `long` | 8 each | few rows |

## Assumptions and limitations

- **`instant bookable`:** 105 missing values became `0` (not instant bookable). This assumes that missing means "no", which may not be true.
- **Price and fee recovery** relies on the fee being exactly 20% of price, which holds for this dataset but may not elsewhere.
- **`availability 365`:** setting out-of-range values to missing leaves about 3.6k gaps. Check whether these should be corrected or dropped depending on the analysis.
- **Outliers:** columns such as `number of reviews` (max 1,024) and `calculated host listings count` (max 332) were kept as plausible real values, without a separate IQR analysis.


```

## How to run

```bash
pip install pandas notebook
jupyter notebook
```
Place the raw CSV where the first notebook cell expects it, then run all cells. The final cell saves `cleaned_data.csv`.

## Possible next steps

- Explore price by borough and room type with charts
- Build a dashboard (Tableau or similar) on the cleaned data
- Use the cleaned data for a price-prediction model with scikit-learn
