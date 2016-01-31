# USTreasuryRates function

This function returns an R data.frame with one row per day and columns for the date and the rates for points on the yield curve from 1 month to 30 years.

The help page for this function lists the start dates for each of the columns, they do not all start exactly on the first business day of January 1962. Furthermore, some random points are missing (NA): for example, the 20-year stopped trading for a while during a fleeting budget surplus.