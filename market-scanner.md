# Market Scanner: read the filing, not the headline

A program that watches Indian stocks through the day. It finds price areas where buyers or sellers stepped in before, reads company filings as they land, and shows a short list with exact levels.

It never places an order. It is a study tool for my own decisions, not investment advice.

## Every story has to pass

![A filing goes through five checks. Weak or old news is stopped, with the reason.](images/scanner-checks.png)

Headlines are often wrong, old, or too small to matter. The scanner opens the company's filing with the exchange, reads it to the end, and uses text recognition on scanned pages. Then Claude reads the same text as a second reader, while the arithmetic stays in ordinary code. In a bench test, a checked story reached the page about 2 seconds after it arrived.

What is left out goes into a closed list with the reason, so I can check the scanner's judgement too.

## Every idea has exact levels

![An example plan on a made-up chart: buy only above a level, a stop and a first target](images/scanner-plan.png)

This chart uses made-up prices. A plan always says where to buy, where the idea is wrong, and a first target the stock can realistically reach.

## How it works

| Part | What I used |
|---|---|
| Market data | Live quotes, order book and candles from my broker's data API, for NSE and BSE stocks |
| Filings and news | Exchange filings, news feeds, PDF text extraction, and OCR for scanned pages |
| Second reader | Claude, with a daily limit on how many stories it reads |
| Analysis | pandas and NumPy, with every indicator formula written out instead of taken from a library |
| Live page | A local web page, plus Excel output |
| Running all day | Token renewal, rate limits, queues, and recovery after a restart |

It grew from October to December 2026 through about 300 documented versions, to about 100,000 lines including its notes and built-in tests. The offline self-test holds more than 4,000 checks and runs in about a minute.

## What a year of backtesting changed

I replayed one year, December 2025 to December 2026, where each day could see only the past. It took 7,442 trades.

| Group | Reached the first target |
|---|---|
| Entry day volume under 1.5 times the average | 29.6% |
| Entry day volume 1.5 times the average or more | 44.2% |
| Confirmed breakouts with that volume | 62.2% |

Only the last group made money overall. The rules changed because of this: low-volume breakouts are now "watch only". Of seven other ideas I believed in, one held up. The other six were switched off.

## Three mistakes worth sharing

**A rejection graded as good news.** A drug regulator's refusal letter contains many of the same words as an approval. Refusals, warning letters and import alerts are now recognised as negative news, with that letter kept as a test.

**Old orders shown as fresh.** News sites repeat orders months later. The scanner now remembers company and amount for twelve months, and treats a repeat as old.

**The right number from the wrong column.** Results tables differ between companies, so profit was sometimes read from the wrong quarter. Columns are now found by their header, and a result is dropped everywhere if a later check disagrees.

## Known limits

- A backtest is not live trading, and one year is a short time.
- Passing every check does not mean a stock will rise. New ideas run on paper first.
- It is one very large file, because it grew quickly. Splitting it into modules is the next clean-up.

[Back to the overview](README.md)
