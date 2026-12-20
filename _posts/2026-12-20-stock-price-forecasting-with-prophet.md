---
title: "Stock Price Forecasting With Prophet: Lessons From 60,000 Stocks | Huzaifa Zahoor"
h1: "What I Learned Forecasting 60,000 Stocks Every Week With Prophet"
description: "How I ran weekly stock price forecasts for about 60,000 stocks with Prophet: history windows, settings by price, guardrails, and how to keep it cheap. Plain English, real numbers."
tag: "Forecasting"
---

At Meyka, every stock page had a forecast chart. You picked a time range, from one month to 7 years, and three lines came out of today's price.

Behind that chart, Python refreshed forecasts for about 60,000 stocks every week. Investing writers even quoted our forecasts and grades in their articles.

I wrote the [full code walkthrough on Medium](https://medium.com/python-in-plain-english/how-i-built-stock-price-forecasts-for-60-000-stocks-with-prophet-850db1bcea26). This post is the plain-English version, with the decisions I'd want a founder or trader to understand before they build one.

## What does a stock price forecast actually show?

A stock price forecast is a range of likely prices. The middle line is the most likely path, and the top and bottom lines show where the price could reasonably land.

Most people look at the middle line. The top and bottom lines are the honest part, because they show how unsure the future really is.

## Why I used Prophet

Prophet is Meta's free, open-source library for forecasting values over time. You give it dates and prices, and it finds the trend and the patterns that repeat.

I picked it because it's free and good enough to run on tens of thousands of stocks. It can also take outside signals, like a daily news sentiment score.

I didn't use those in this version, but they're a big reason I'd pick Prophet again.

## One history window doesn't fit every forecast

I ran three separate forecasts, and each one looked at a different amount of history.

| Forecast | Looks ahead | Trained on |
|---|---|---|
| Monthly | 30 days | Last 1 year of prices |
| Quarterly | 13 weeks | Last 2 years |
| Multi-year | 7 years (84 months) | Last 5 years |

A 30-day forecast should care about recent prices, so old data mostly adds noise. A 7-year forecast needs the longer view, or one bad quarter bends the whole line.

The multi-year forecast also needed at least 24 data points. Stocks with less history were skipped instead of getting a forecast built on almost nothing.

There was a weekly forecast at first too. I removed it, because the monthly one covered the short term well enough and it was one less job to run.

## Cheap and expensive stocks need different settings

This was the part I tuned the most. Prophet has a setting that controls how easily the trend line can bend, and one value for every stock didn't make sense.

So I split stocks into five price buckets, with looser settings for cheap stocks and stiffer ones for expensive stocks. Stocks under $10 got 10 times more room to bend than stocks over $200.

Prophet's defaults are built for business data like sales. My first versions were much looser, and my settings file still has comments like "reduced from 0.5" from all the times I cut the values down.

## The guardrails that mattered

Prophet will happily predict a negative stock price if the trend points down long enough. So every forecast got clipped at zero.

On the 7-year forecast, I also forced the range to be at least 5% wide on each side. Some forecasts came out with a range so thin it looked like a promise, and nobody can be that sure about 7 years.

## Making 60,000 forecasts a week affordable

Prophet isn't fast, because it fits a new model for every stock and every forecast. So I spread the work out.

I split the stocks into 7 groups and ran one group per day. That's about 8,600 stocks a day, and every stock still got a fresh forecast once a week.

Each day's group ran in chunks of 500 stocks, with one database query per chunk instead of one per stock. Python's multiprocessing then ran one stock per CPU core.

The quarterly forecast only ran on the first Saturday of each month. It moves slowly, so refreshing it every week would have wasted compute.

## Where the data lived

The first version stored prices in MongoDB. I moved them to TimescaleDB, a PostgreSQL extension made for time series data, because it handles this kind of data much better.

The full forecast lines went back into TimescaleDB for the charts. A small summary row per stock went to the main app database, so pages could load the 1, 3, 5 and 7-year numbers fast.

Those four numbers also fed into the stock grade, the score from A+ to F that Meyka gave every stock.

## What I'd tell you before you build one

**Show the range on the chart.** The top and bottom lines are the honest part of any forecast.

**Expect backtests to lie a little.** Forecasts can look perfect on past data and fall apart when the real market opens.

**Plan the compute first.** Fitting a model per stock adds up fast, so decide how often each forecast really needs to refresh.

## Common questions

### Can Prophet predict stock prices accurately?

Prophet finds the trend and repeating patterns in past prices. On its own, it can't see news, earnings surprises or a market crash coming, so treat its output as a range, never a buy or sell signal.

### How long does it take to forecast thousands of stocks?

It depends on your server, but plan for one model fit per stock per forecast. Splitting the work by day, batching database reads and using every CPU core is what made 60,000 stocks a week possible.

### Can I add news or sentiment to a Prophet forecast?

Yes. Prophet calls these extra inputs regressors, and you can add a daily sentiment score or any other signal as one.

## Want forecasts in your product?

I build [AI stock research tools](/ai-fintech-chatbot-development/) and the [data pipelines](/financial-data-pipelines/) behind them. The full code walkthrough is on [Medium](https://medium.com/python-in-plain-english/how-i-built-stock-price-forecasts-for-60-000-stocks-with-prophet-850db1bcea26), and my [stock price forecast repo on GitHub](https://github.com/huzaifazahoor/stock-price-forecast) uses the same Prophet approach.

Tell me how many stocks you track and how far ahead you want to see, and I'll tell you how I'd build it.
