# Predicting Hotel Booking Cancellations

## Executive Summary

Hotels face uncertainty when reservations are canceled, making staffing, room availability and revenue planning more difficult. Using 119,206 historical bookings from two Portuguese hotels, this project developed a model to estimate cancellation risk and identified booking lead time, previous cancellations and booking market segment as informative factors. On held-out data, flagging reservations with at least a 25% predicted cancellation risk identified 86% of actual cancellations. Under illustrative decision costs, this approach reduced estimated costs by 35.7% compared with flagging every reservation, suggesting a potential benefit for targeted booking confirmations and inventory planning.

## Full Report

[View the Full Statistical Report](https://nmelnikoff19.github.io/hotel-cancellation-analysis/Final-STAT-796-Grad-Project.html)

If GitHub displays the HTML source instead of the rendered report, download the HTML file and open it in a web browser.

## Reproduce the Analysis

1. Download or clone this repository.
2. Open [Hotel_Cancellation_Analysis.Rmd](./Hotel_Cancellation_Analysis.Rmd) in RStudio.
3. Install the required R packages if needed:

   ```r
   install.packages(c("tidyverse", "pROC", "rmarkdown", "knitr"))
   ```

4. Select **Knit to HTML**. The R Markdown file retrieves the public dataset directly, so an internet connection is required.

## Data Source

Antonio, N., de Almeida, A., & Nunes, L. (2019). Hotel booking demand datasets. *Data in Brief, 22*, 41–49.

[Public dataset (TidyTuesday)](https://github.com/rfordatascience/tidytuesday/tree/master/data/2020/2020-02-11)

---
Graduate Project | STAT 796 — Categorical Data Analysis
