This function returns an R data.frame with one row per day and columns for the date and the rates for points on the yield curve from 1 month to 30 years.

The rate data is in "percent" format: 7.82, for instance, which indicates 7.82% or 0.0782

The help page for this function lists the start dates for each of the columns, they do not all start exactly on the first business day of January 1962. Furthermore, some random points are missing (NA): for example, the 20-year stopped trading for a while during a fleeting budget surplus.

See the [[PrintYieldCurves function]] page for an example of what you can do with the data.

### Code sample

```
> Sys.Date()
[1] "2016-02-01"
> library(ustreasuries)
> all_data = USTreasuryRates()
> tail(all_data)
Source: local data frame [6 x 14]

     Id   NEW_DATE BC_1MONTH BC_3MONTH BC_6MONTH BC_1YEAR BC_2YEAR BC_3YEAR
  (dbl)     (date)     (dbl)     (dbl)     (dbl)    (dbl)    (dbl)    (dbl)
1  6521 2016-01-22      0.26      0.31      0.41     0.47     0.88     1.11
2  6522 2016-01-25      0.25      0.31      0.42     0.47     0.88     1.10
3  6523 2016-01-26      0.29      0.31      0.45     0.47     0.85     1.07
4  6524 2016-01-27      0.28      0.32      0.43     0.47     0.84     1.07
5  6525 2016-01-28      0.26      0.35      0.45     0.47     0.83     1.05
6  6526 2016-01-29      0.22      0.33      0.43     0.47     0.76     0.97
Variables not shown: BC_5YEAR (dbl), BC_7YEAR (dbl), BC_10YEAR (dbl), BC_20YEAR
  (dbl), BC_30YEAR (dbl), BC_30YEARDISPLAY (dbl)
```