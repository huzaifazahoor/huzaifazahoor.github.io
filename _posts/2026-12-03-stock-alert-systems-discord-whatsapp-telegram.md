---
title: "Stock Alert Systems for Discord, WhatsApp and Telegram | Huzaifa Zahoor"
h1: "How I Build Stock Alert Systems for Discord, WhatsApp and Telegram"
description: "How I build stock alert systems that fire on time, never send the same alert twice, and match the chart traders see. Real projects, real numbers."
tag: "Stock Alerts"
---

I once wrote 100 price alert rules for 20 test users, then crashed the system on purpose to see what would break. 40 alerts fired, and there were 0 duplicates.

That test matters more than any feature list. A stock alert system has two jobs. It has to send the alert when the rule matches, and send it only once. Most of the work goes into the second job.

I've built stock alert systems for Discord communities, WordPress sites and WhatsApp users over 6 years. Here is how I build them, and the problems I plan for before I write any code.

## What is a stock alert system?

A stock alert system watches market data, checks it against your rules, and sends you a message when a rule matches. The rule can be simple, like "tell me when AAPL goes above $200", or a full strategy with indicators and filters.

The message goes wherever you already are. That's usually Discord, WhatsApp, Telegram or email.

Every alert system I build has four parts:

1. **Data feed.** Prices, indicators, insider trades, analyst upgrades or anything else you trade on.
2. **Rules.** The conditions each user or channel cares about.
3. **Checker.** The code that compares new data with every rule.
4. **Sender.** The part that formats the message and delivers it to the right channel.

Most bugs live between the checker and the sender. That's where an alert gets lost, or sent twice.

## Picking the channel

The channel depends on who gets the alert.

| Channel | Best for | What I've built |
|---|---|---|
| Discord | Trading communities, many members in one place | Insider trade and analyst rating alerts from a WordPress site, plus stock and crypto screeners that post to Discord |
| WhatsApp | Traders who live on their phone | A real-time WhatsApp chatbot for Saudi Exchange data on OpenAI's API |

I've built Discord alerts more than any other channel, because trading communities already run there. One client had a WordPress site with insider transactions, upgrades and downgrades.

I added custom filters for the alert conditions, and the site now sends the matching alerts to Discord channels on its own.

WhatsApp works well for single users. A client in Saudi Arabia asked me for a WhatsApp chatbot where you send a ticker and get the analysis back, and it has had no downtime since launch.

Telegram works the same way for personal bots and small groups. The checker stays the same, and only the sender changes.

## Problem 1: The same alert sent twice

This one kills trust fast. If a trader gets the same "BUY" alert three times, they start to wonder which other alerts are wrong.

Duplicates usually come from crashes and retries. The system sends the alert, crashes before it saves that it sent it, restarts, and sends it again.

In my Kafka and Flink build, the rule gets deleted the moment it fires, inside the same saved state that tracks the data. Flink saves that state and the Kafka position together, so after a crash both roll back to the same point. That's how 40 alerts fired with 0 duplicates.

You could build the same thing with a Python consumer and Redis. But if it updates Redis and crashes before it saves its Kafka position, the trade gets counted twice.

In simpler systems, you can give every alert a key made from the rule, the user and the channel. If that key was already sent, the sender skips it.

## Problem 2: Alerts lost in a crash

The opposite problem is just as bad. The system goes down for three minutes, and every alert in those three minutes is gone.

I tested this on purpose. With no checkpoints, I killed the worker, and my 1-minute candles jumped from 10:38 to 10:42.

With checkpoints every 10 seconds, the job restarted on its own and picked up where it stopped. The candle for the crash minute still came out whole, with all 723 trades in it.

The full code and write-up for that build are [on GitHub](https://github.com/huzaifazahoor/kafka-flink-crypto-pipeline).

## Problem 3: The alert doesn't match the chart

Traders check every alert against their own chart, usually on TradingView. If your alert says RSI is 29 and their chart says 31, they stop trusting your bot.

Indicator math has small details that change the result, like how the first value is seeded and which price you use. That's why I wrote pine_ta, a Python library for technical indicators whose numbers come out the same as TradingView. My freelance clients kept asking for indicators, so I made it a library and put it on PyPI.

Wrong signals are worse than no signals. They give traders false confidence to enter trades that should never exist.

## Problem 4: Your feed is slower than you think

An alert can't be faster than the data behind it. Many market data plans send prices with a 15 minute delay, and your alert will be 15 minutes late too.

So the first question is which data plan you have. If you want instant price alerts on a delayed feed, you need a faster feed, and no amount of code fixes that.

Rate limits matter too. Some data providers' free plans give 500 requests per day, which runs out fast if you check every stock every minute.

## Problem 5: Too many alerts

An alert channel that pings all day gets muted. Once it's muted, the one alert that matters gets missed too.

That's why filters come first. In the WordPress project, the filters decide which insider trades and rating changes count, and only those reach Discord.

## Scheduled scans or live streams?

Not every alert system needs streaming. It depends on how fast the data changes and how fast the trader acts.

Insider trades, analyst ratings and end-of-day signals work fine on a scheduled scan. For live price alerts, I use a stream, with Kafka moving the trades and Flink checking every rule as trades pass by.

Start with a schedule if you can. It's cheaper to run and easier to fix.

## Common questions

### Can one alert go to Discord, WhatsApp and Telegram at the same time?

Yes. The cleanest way is one checker and a separate sender for each channel, so a slow or broken channel doesn't hold up the others.

### Does the alert system need to run all the time?

Yes. It has to run on a cloud server so it keeps watching the market when your laptop is off.

### Can alerts use my own strategy, not just price levels?

Yes. I've built signal generators with buy and warning signals, an EMA and SMA crossover scanner, and daily reports on a client's own percentage-increase strategy.

## Need an alert system built?

I build [stock alert systems](/stock-alert-system-development/) and [trading bots](/trading-bot-development/) for traders, trading communities and fintech teams. Tell me your exchange, your data source, your rules and where you want the alerts, and I'll tell you how I'd build it.

If your alerts also need clean data behind them, read [how I build financial data pipelines for stock market apps](/blog/financial-data-pipelines-for-stock-market-apps/).
