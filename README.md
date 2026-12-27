# Falcon and the Market Scanner

Two personal projects by **Mohammed Mansoor**, AI Data Engineer in Bengaluru, India.

| | What it does | Built with |
|---|---|---|
| [**Falcon**](falcon.md) | Controls a Windows laptop by voice. Everyday commands run without asking an AI model; Claude is used only for questions and new tasks. | Python, on-device speech recognition, Windows UI Automation, Claude, PySide6, WebSockets, Cloudflare Workers |
| [**Market Scanner**](market-scanner.md) | Watches the Indian stock market all day, reads company filings as they land, and shows only the news that passes its checks. | Python, pandas, NumPy, live market data API, PDF and OCR reading, Claude, walk-forward backtesting |

![Falcon has two roads: known commands go straight to the click, questions go through Claude first](images/falcon-two-roads.png)

## What these projects show

- **AI used where it helps, and only there.** Falcon answers most commands with plain rules. The scanner lets Claude read, while ordinary code does the arithmetic.
- **AI output that gets checked.** In the scanner, a filing is read twice, by rules and by Claude, and a story is held back when the two disagree.
- **Testing on real use.** Both projects improve from their own logs. A mistake found in daily use becomes a test, so it can't quietly come back.
- **Honest measurement.** Ideas that failed the backtest are switched off, and the failures are written down next to the wins.

## How they were built

I decide what gets built: the requirements, the rules, the daily testing on my own laptop and in live markets, and what counts as wrong. Claude, by Anthropic, writes most of the code under my direction. Working this way, and knowing when not to trust the AI, is a large part of what I learned.

## About the code

The source code is private. This page has descriptions, pictures and results only. In an interview I'm happy to share my screen and walk through any part of it.

[Contact me on LinkedIn](https://www.linkedin.com/in/mohammed-mansoor1528/)

---

Personal projects, not connected to my employer or its clients. © 2026 Mohammed Mansoor. All rights reserved, see [LICENSE](LICENSE.md).
