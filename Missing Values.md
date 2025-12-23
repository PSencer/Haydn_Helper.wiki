# Missing Values

I checked for missing values using pandas' `isnull()` and `isna()` functions.

**No missing values were found in any column.**

All 3,000 rows contain complete data across all 31 features:

| Column Category | Number of Columns | Missing Values |
|----------------|-------------------|----------------|
| Identifiers | 3 | 0 |
| Categorical | 2 | 0 |
| Continuous Numerical | 7 | 0 |
| Discrete Numerical | 7 | 0 |
| Challenge Indicators | 6 | 0 |
| Encoded Features | 2 | 0 |
| One-Hot Encoded | 4 | 0 |
| **TOTAL** | **31** | **0** |

This makes sense, as the original data is almost definitely synthetic.
During [[Data Transformation]], I didn't do anything that would erase data,
so all the cells of the dataset are 100% full.
