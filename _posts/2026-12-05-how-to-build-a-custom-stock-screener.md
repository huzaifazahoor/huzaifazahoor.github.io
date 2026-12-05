---
title: "How to Build a Custom Stock Screener | Huzaifa Zahoor"
h1: "How I Build Custom Stock Screeners (and When Pine Script Isn't Enough)"
description: "How I build custom stock screeners: finding data when there's no API, writing indicators that match pro platforms, fast refreshes, safe custom formulas, and when Pine Script is enough."
tag: "Stock Screeners"
---

A client on Fiverr asked me for a "simple stock screener". We agreed on a budget, and then I opened his requirements doc.

It had 9 technical indicators, each with 15+ settings, plus two-timeframe logic, Islamic finance filters, stocks and crypto. That was easily 120+ hours of work, and the budget needed to be about 10x higher to do it properly.

"Stock screener" can mean a weekend project or a full quant platform. I've built 15+ of them for the US, Nigeria, Nepal, Canada and crypto markets, and this is how I build them.

## What is a custom stock screener?

A custom stock screener takes a list of stocks and filters it down to the few that match your rules. The rules can be price and volume, fundamentals like P/E, technical indicators like RSI, or your own formulas.

Free screeners like Finviz work until your strategy needs something they don't have. A custom screener runs your exact rules, on your data, for the market you trade.

Every screener I build has five parts:

1. **Data.** Prices, fundamentals and anything else the rules need.
2. **Indicators.** The math that turns raw prices into RSI, MACD, moving averages or your own signals.
3. **Refresh jobs.** Scheduled jobs that keep everything fresh.
4. **Filters.** The part users click, type and sort.
5. **Hosting.** Somewhere cheap and stable to run it all.

## Step 1: Find the data, even when there's no API

Data is the hardest part of most screeners. It decides what you can build, how fresh it is and what it costs to run.

One client wanted a screener for an African stock exchange with no budget for paid data. The exchange had no public API, no developer portal and no docs.

So I watched the exchange website's network requests in the browser dev tools. I found a hidden endpoint that returned daily prices for all 148 stocks in one request.

Historical prices came from a chart widget, keyed by codes I had to scrape from 148 company pages. Fundamentals came from a third-party site, buried inside a JavaScript file.

That was four sources with four formats, and the data cost was $0.

US stocks have the opposite problem. There's plenty of data, but free plans cap you at 250 to 500 API calls a day.

For a 900-stock screener, I used Financial Modeling Prep first and switched to Twelve Data on its own whenever the first one hit its limit. When one source fails, the other takes over, and that screener has 99%+ uptime.

## Step 2: Write indicators that match the charts

Traders check your screener against TradingView or another platform they trust. If your RSI says 29 and their chart says 31, they stop trusting the screener.

For the African exchange, I wrote RSI, MACD and five moving averages from scratch in about 80 lines of plain Python. The MACD had an EMA alignment bug that took me two hours to find, which is exactly the kind of bug that makes numbers look right but not match.

For the 900-stock screener, the client's strategy used RS Rating and custom Wave indicators that no standard screener had. I built both and checked them against professional platforms, where they matched within 0.01%.

I also wrote pine_ta, a Python library whose indicator numbers come out the same as TradingView. It's on PyPI, and it saves me from fighting TA-Lib installs on every project.

## Step 3: Make it fast

Doing one stock at a time is the easiest way to build a slow screener.

The 900-stock screener works in batches of 100 and saves each batch to PostgreSQL in one bulk write. A full refresh finishes in under 10 minutes, and a single stock updates in 2 to 3 seconds.

For an options screener tracking 1,300+ stocks, one-at-a-time pulls took 36 minutes. Running them in parallel cut that to under 6, which made a 15 minute refresh possible.

## Step 4: Let users build their own filters, safely

Good screeners let users combine filters. In the 900-stock screener, traders stack RS Rating, wave values, price bands and signals to narrow 900 stocks down to 10 to 20 in seconds.

Some clients want more than filters. A US client wanted users to type their own intrinsic value formulas and run them in steps.

So I built a safe formula engine with autocomplete. Users can type any valuation formula without breaking the app, and a funnel shows how many stocks passed each step.

The boring details matter here too. Sorting has to handle missing values, because a stock with no P/E shouldn't crash the table or jump to the top.

## Step 5: Keep the running cost low

A screener runs every day for years, so the monthly bill matters more than people expect.

The African exchange screener runs Django on Google Cloud Run, with the data jobs as Cloud Functions on a scheduler and PostgreSQL on Supabase. It updates 148 stocks every hour during market hours for under $40 a month.

Cloud Functions cost nothing when they're idle. For a screener that refreshes on a schedule, you only pay while the refresh runs.

## Pine Script or a custom screener?

Pine Script is great for what it was built for. If you want a strategy or an alert on one chart, and TradingView has the data, start there.

The options screener client tried Pine Script first, and it hit a wall. Pine Script is a chart tool, so it couldn't pull options data or scan many stocks into one ranked table.

You need a custom screener when you need:

- Data TradingView doesn't give Pine Script, like options chains or a client's own database
- One ranked table across hundreds or thousands of stocks
- Custom formulas your users type themselves
- Your own users, logins, watchlists or subscriptions

I once built a full private stock market product around a client's custom trading strategy, the kind TradingView doesn't support. He messaged me on a Thursday night, and I delivered on Friday night.

## Lessons I'd tell any client

**Backfill history on day one.** On the African exchange screener, I didn't, and indicators like the 200-day moving average sat empty for the first month.

**Expect scrapers to break.** One source site tested a new layout, and my scraper broke until I fixed it.

**Let the trader tune the filters.** My first presets on the options screener were too tight, and one scan returned zero results on quiet days.

The client ran the numbers and came back with better values. I set up the filters, but the trader knows the market.

## Common questions

### How long does it take to build a custom stock screener?

It depends on the data and the rules. The African exchange screener took three weeks, and the real-time options screener took six.

### Can you build a screener for any stock exchange?

Usually, yes. If the exchange shows prices somewhere, there's normally a way to get them, like the hidden endpoint I found for the African exchange.

### Do I need to pay for market data?

Not always. The African exchange screener runs on $0 of data, and the 900-stock screener runs on free API plans with a fallback.

Paid data makes sense when you need real-time prices or options data.

## Need a screener built?

I build [custom stock screeners](/stock-screener-development/) for traders, trading communities and fintech teams. You can read the full stories in the [African exchange screener](/case-study/african-exchange-screener/), [900+ stock technical screener](/case-study/technical-stock-screener-900-stocks/) and [options screener](/case-study/larry-jones-options-screener/) case studies.

Tell me your exchange, your filters and your data source, and I'll tell you how I'd build it.
