```
library(ustreasuries)
```
* **EuroCall** Calculate the price of a European call option with or without dividends
* **EuroPut** Calculate the price of a European put option with or without dividends
```
# Hull 7th edition Ch 13 P 294
Stock     <- 42
Exercise  <- 40
Time      <- 0.50
Interest  <- 0.10
Yield     <- 0
sigma     <- 0.20

ans_c <- EuroCall(Stock, Exercise, Time, Interest, Yield, sigma)
ans_p <- EuroPut(Stock, Exercise, Time, Interest, Yield, sigma)

writeLines(paste0("c = ", round(ans_c,2), ", p = ", round(ans_c,2)))
#> c = 4.76, p = 4.76
```
* **EuroPut** Calculate the price of a European put option with or without dividends