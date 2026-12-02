# Predicting Hotel Booking Cancellations

## Executive summary

Hotels can reduce uncertainty about room availability by identifying reservations likely to cancel. Using historical bookings from two Portuguese hotels, this project developed a model that distinguished canceled from kept reservations substantially better than a simple baseline. Longer booking lead times, previous cancellations and booking market segment were particularly informative. Under illustrative decision costs, targeting bookings with at least 25% predicted cancellation risk reduced estimated costs by 35.7% compared with flagging every booking.

## Full report

[View the rendered HTML report](Final STAT 796 Grad Project.html) (download and open in a browser if GitHub displays the HTML source).

## Reproduce the analysis

Open `Hotel_Cancellation_Analysis.Rmd` in RStudio and knit to HTML. The report retrieves the public dataset directly; an internet connection is required. Install dependencies once in the R console if needed:

```r
install.packages(c("tidyverse", "pROC", "rmarkdown", "knitr"))
```

## Data

Antonio, N., de Almeida, A., & Nunes, L. (2019). Hotel booking demand datasets. *Data in Brief, 22*, 41–49. [Public dataset](https://github.com/rfordatascience/tidytuesday/tree/master/data/2020/2020-02-11).
