---
title: "Financial Data Pipelines for Stock Market Apps | Huzaifa Zahoor"
h1: "How I Build Financial Data Pipelines for Stock Market Apps"
description: "What 6 years of building stock market software taught me about data pipelines: stock splits, earnings refreshes, ADR currency bugs, slow pulls and silent failures."
tag: "Data Pipelines"
---

The first version of an options screener I built took 36 minutes to pull its data. The market moves a lot in 36 minutes.

I changed the pipeline to run requests in parallel, and the same pull dropped to under 6 minutes. The screener itself stayed the same, and that one pipeline change is what made it usable during market hours.

I've spent 6 years building stock market software, and the pipeline is almost always where things break first. Here is how I build them, and the problems I plan for before writing any code.

## What is a financial data pipeline?

A financial data pipeline pulls market data from a source, cleans it, stores it, and keeps it fresh on a schedule. The source can be a market data API, a broker, an exchange feed or a client's own database.

In a stock market app, screeners, charts, alerts, valuation formulas and AI tools all read from the tables the pipeline fills. If the data is wrong, every feature built on top of it is wrong too.

Most of my pipelines have four steps:

1. **Extract.** Pull prices, fundamentals, earnings dates or options chains from the source.
2. **Clean.** Fix types, drop bad rows, handle splits and convert currencies.
3. **Load.** Write to PostgreSQL, a warehouse, or Parquet files on S3.
4. **Schedule.** Run each job on the right timer, and check the result after every run.

The steps are simple. Stock market data is what makes them hard.

## Problem 1: Stock splits break your history

When a stock splits 2 for 1, the price halves overnight. The company didn't lose half its value, but a pipeline that only appends new prices will think it did.

Your chart shows a 50% crash, and your RSI and moving averages go wild. A "top losers" list can put a healthy stock right at the top.

So when a split comes in, my pipelines adjust the past prices to match the new share count. In the valuation screener I built for a US client, split handling runs in the automated pipeline on Google Cloud, next to the daily price updates.

## Problem 2: Fundamentals go stale after earnings

Prices change every second. Fundamentals change a few times a year, right after each earnings report.

A lot of tools refresh fundamentals on a fixed timer, like once a week. That means for up to a week after earnings, the screener runs on old revenue, old debt and old cash numbers.

In that same valuation screener, fundamentals refresh right after each earnings report instead. The screener also has a 30-day earnings calendar, so the pipeline knows which stocks report soon.

This mattered a lot for that client. Users write their own intrinsic value formulas, and stale inputs would make every formula wrong.

## Problem 3: Foreign stocks and currency

That client wanted foreign stocks too. ADRs like TSM and BABA trade in US dollars, but their financial statements are not in dollars.

If you mix a USD price with cash and debt in another currency, your Enterprise Value is nonsense. So I built a separate ADR pipeline that converts cash and debt to USD before any valuation math runs.

Banks needed their own rule too. For banks, the screener uses market cap in place of Enterprise Value.

## Problem 4: Two numbers that look the same

The client hired me to replace a tool that mixed up Market Cap and Enterprise Value. Both are big dollar numbers, both sit next to each other in most data feeds, and one wrong field name is enough to swap them.

My fix was to pick a reference and test against it. For that screener, Market Cap and EV had to match the Yahoo Finance website, and any number that didn't match meant a bug in my pipeline.

Pick a source your users already trust, and compare against it. "Looks about right" isn't a test.

## Problem 5: Slow pulls

This is the 36 minute problem from the start.

The options screener tracks 1,300+ stocks for a paying trading community, with options data refreshed every 15 minutes during market hours. Pulling one stock at a time took 36 minutes, so a 15 minute refresh was impossible.

Running the requests in parallel cut it to under 6 minutes. If you need data every 15 minutes, the pull has to finish well inside 15 minutes, with room for the API to have a slow day.

You can read the full story in the [options screener case study](/case-study/larry-jones-options-screener/).

## Problem 6: Updated rows get missed

Incremental loads only pull rows that are new since the last run. They're fast, but there's a trap.

When I was learning dbt, I filtered on the order date. Then I changed the status of an old order, and the incremental run missed it because its date wasn't new.

Now two of my tables disagreed. The fix is to filter on an `updated_at` column, and run a full refresh now and then.

Market data has the same problem. Companies restate past earnings, and data providers fix old prices.

## Check every run, or it fails quietly

The worst pipeline bug doesn't crash. It runs, says "success" and writes half the data.

For one client, I built AWS Glue pipelines that moved MS SQL Server data to S3 as Parquet files. After each run, a reconciliation job checks the schemas and the file sizes.

If a table suddenly loses a column or a file is much smaller than usual, we know before anyone builds a report on it.

You don't need anything fancy here. Count the rows, compare the schema with the last run, and alert someone when it looks off.

## The tools I use, and when

I don't start with the biggest tool. I start with what the job needs.

| Job | What I use |
|---|---|
| A few scheduled pulls a day | Cloud Functions or Lambda with a scheduler |
| Many jobs that depend on each other | Apache Airflow |
| Moving large tables to a data lake | AWS Glue, writing Parquet to S3 |
| Transforming data inside a warehouse | dbt, on Snowflake or Databricks |
| Live price streams and instant alerts | Kafka with Apache Flink |

At Meyka, the AI stock research platform where I was founding engineer, I built scheduled ETL jobs that pulled, cleaned and stored market data for 60,000+ stocks and cryptos across 10 markets. They ran on GCP first and later on AWS.

Along the way we cut the GCP bill from $1,200 to $600 a month. Then we moved to AWS with zero downtime.

For live data, I built a learning project that streams Binance trades through Kafka into Flink to build 1-minute candles and fire price alerts. It had exactly-once delivery and lost zero data in crash tests.

The [code is on GitHub](https://github.com/huzaifazahoor/kafka-flink-crypto-pipeline) if you want to see how it works.

Pick the refresh speed your users actually trade on. A daily valuation screener and a live alert bot need very different pipelines.

## Common questions

### How often should stock market data update?

It depends on how your users trade. End-of-day data is fine for valuation and long-term screening.

Active options traders needed a 15 minute refresh in my options screener. Alert bots usually need live data.

### Do I need Airflow for a stock screener?

Not always. A few scheduled cloud functions can run a small screener just fine.

Airflow starts to pay off when you have many jobs that depend on each other, like prices, then indicators, then signals, then alerts.

### What breaks most often in stock data pipelines?

In my experience, it's market events like stock splits, earnings updates and foreign currency. The code usually works, and the data is what surprises you.

## Need a pipeline built?

I build [financial data pipelines](/financial-data-pipelines/) and [stock screeners](/stock-screener-development/) for traders, trading communities and fintech teams. Tell me your exchange, your data source and how fresh the data needs to be, and I'll tell you how I'd build it.