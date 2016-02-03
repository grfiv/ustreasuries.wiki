```
library(ustreasuries)
```
* **EuroCall** Calculate the price of a European call option with or without dividends
* **EuroPut** Calculate the price of a European put option with or without dividends
```
# Hull 7th edition Ch 13 P 294
Stock     <- 42    # S_0
Exercise  <- 40    # K
Time      <- 0.50  # T
Interest  <- 0.10  # r
Yield     <- 0     # q
sigma     <- 0.20  

ans_c <- EuroCall(Stock, Exercise, Time, Interest, Yield, sigma)
ans_p <- EuroPut(Stock, Exercise, Time, Interest, Yield, sigma)

writeLines(paste0("c = ", round(ans_c,2), ", p = ", round(ans_p,2)))
#> c = 4.76, p = 0.81
```
* **DeltaCall** Amount call-option price changes given a change in asset price
```
# Hull, 7th edition Ch 17 p 363
Stock    <- 49     # S_0
Exercise <- 50     # K
Time     <- 20/52  # T
Interest <- 0.05   # r
Yield    <- 0      # q
sigma    <- 0.20

ans <- DeltaCall(Stock, Exercise, Time, Interest, Yield, sigma)

writeLines(paste0("Delta call: when the asset price changes by Delta_S,\n",
                  "                the option price changes by Delta_S*",round(ans, 3)))
#> Delta call: when the asset price changes by Delta_S,
#>                 the option price changes by Delta_S*0.522
```
* **DeltaPut** Amount put-option price changes given a change in asset price
```
# Hull, 7th edition Ch 17 p 362,3
Stock    <- 49     # S_0
Exercise <- 50     # K
Time     <- 20/52  # T
Interest <- 0.05   # r
Yield    <- 0      # q
sigma    <- 0.20

dcall <- DeltaCall(Stock, Exercise, Time, Interest, Yield, sigma)
dput  <- DeltaPut(Stock, Exercise, Time, Interest, Yield, sigma)

writeLines(paste0("Delta put: when the asset price changes by Delta_S,\n",
               "               the option price changes by Delta_S*",round(dput, 3),
               "\nDelta put = Delta call - 1? ", dput == dcall-1))
#> Delta put: when the asset price changes by Delta_S,
#>                the option price changes by Delta_S*-0.478
#> Delta put = Delta call - 1? TRUE
```
![Delta plot](https://github.com/grfiv/ustreasuries/blob/master/Wiki_images/deltaplot.png)
* **ThetaCall** the decay in the value of a call or a portfolio of calls as time passes
```
# Hull, 7th edition Ch 17 p 367
Stock    <- 49     # S_0
Exercise <- 50     # K
Time     <- 20/52  # T
Interest <- 0.05   # r
Yield    <- 0      # q
sigma    <- 0.20

thcall <- ThetaCall(Stock, Exercise, Time, Interest, Yield, sigma)

writeLines(paste0("Theta:            ", round(thcall, 2),     "\n",
                  "per calendar day: ", round(thcall/365, 4), "\n",
                  "per trading day:  ", round(thcall/252, 4)))
#> Theta:            -4.31
#> per calendar day: -0.0118
#> per trading day:  -0.0171
```
![ThetaCall vs Stock Price](https://github.com/grfiv/ustreasuries/blob/master/Wiki_images/thetacall.png)