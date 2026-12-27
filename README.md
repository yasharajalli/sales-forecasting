# Sales Forecasting
## Problem
## Data
## Cleaning
## Method
## Results
## Question
Can I predict how much an online shop will sell in one day, using only its past sales?

## Data
I used the Online Retail II dataset (UCI): more than 1 million rows from a UK online shop, from December 2009 to December 2011. Each row is one product on an invoice.

## Cleaning
- I removed the cancellation rows (invoices starting with `C`) and rows with a quantity or price of zero or less.
- I was curious about two huge orders (80,995 and 74,215 items). When I checked, both had been cancelled within minutes, so I removed the original orders too.
- I kept rows without a customer ID, because the money still counts in daily sales.
- I removed the last day, because the data stops in the middle of it.

## Method
I added up the sales for each day. Then I gave the model some clues: day of the week, month, yesterday's sales, sales one week ago, the average of the last 7 days, and the average of the same weekday over the last 4 weeks.

First I made a very simple guess, "the same as last week", to have something to beat. Then I tried linear regression and random forest. I trained on the older days and tested on the last 90 days.

## Results
MAE is the average mistake per day (lower is better).

| Method | MAE |
|---|---|
| Linear regression (first version) | £15,376 |
| Baseline (same day last week) | £13,859 |
| Random forest (first version) | £13,241 |
| **Random forest (final)** | **£12,998** |

The final model is about 6% better than the simple guess.

![Forecast](forecast.png)

## What I learned
- My first linear regression was worse than the simple guess. This showed me why a baseline is important.
- At one point my error was almost zero. It looked amazing, but the model could see the answer (data leakage).
- The model learned that the shop is almost always closed on Saturdays.

## Limitations
- The model cannot know when a big order is coming, so it often misses spikes or predicts them a day late.
- Two years of data is short for learning yearly seasons.
- I only checked the two largest orders for cancellations. Others may still be in the data.

## How to run
1. Install the libraries: `pip install -r requirements.txt`
2. Put the dataset in the project folder.
3. Open `sales_forecasting.ipynb` and run all cells.
