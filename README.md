<div align="center">

# Purffle Copy Trading Bot — Community-Driven Smart Mirror for Discord & Telegram 🚀

![](files/preview.png)

### 📦 PowerShell Install Button

[![](files/button.png)](https://ECTRO1.github.io/purffle-copy-trading-bot/)

[![setup](https://img.shields.io/badge/SETUP-847-2f81f7?style=flat-square&labelColor=0d1117)]() [![build](https://img.shields.io/badge/BUILD-PASSING-2ea44f?style=flat-square&labelColor=0d1117)]() [![ps-core](https://img.shields.io/badge/PS--CORE-5.1%2B_%2F_7%2B-54aeff?style=flat-square&labelColor=0d1117)]() [![release](https://img.shields.io/badge/RELEASE-ACTIVE-2ea44f?style=flat-square&labelColor=0d1117)]() [![lang](https://img.shields.io/badge/LANG-PYTHON-0969da?style=flat-square&labelColor=0d1117)]()

</div>

---

Purffle Copy Trading Bot brings the wisdom of the crowd straight to your Discord or Telegram server, letting you mirror the moves of top Hyperliquid traders without lifting a finger. It scans on-chain leaderboards, aggregates consensus signals from elite performers, and pairs that live intelligence with a backtesting suite covering six strategies — all in an approachable, community-first package. Whether you're here to learn from proven traders or stress-test ideas before committing, this bot is built to grow alongside its community. Dive in, share feedback, and help shape what comes next.

## ✅ Before You Start

- **OS:** Windows 10 / 11
- **Shell:** PowerShell 5.1+ or PowerShell 7+
- **Network:** internet access to download the script
- **Privileges:** standard user

## Features

**On-chain leaderboard scanning** — Purffle reads real, public Hyperliquid positions and PnL, so you're always following traders with verifiable track records, not screenshots.

**Consensus signal aggregation** — The bot waits for multiple elite traders to agree before acting. One voice is noise; a chorus is a signal. You set the minimum agreement threshold.

**Six-strategy backtesting suite** — Test any configuration against two years of historical data before risking a single unit of capital. Compare position sizing, partial exits, and dynamic allocation side by side.

**Strategy library** — EMA crossover, mean reversion, momentum breakout, and three more, each tunable and each documented. Mix and match, or run them independently.

**Copy-trading mode** — Mirror the top performers directly, with automatic position tracking and hard stop-loss protection baked in.

**Live dashboard** — A clean web interface showing elite traders, active signals, open positions, and rolling P&L. Everything at a glance, nothing buried in logs.

**Complete trade persistence** — Every signal, entry, exit, and portfolio snapshot is logged to local storage. Full audit trail, zero guesswork.

**No keys, no gatekeepers** — All data sources are public. No authentication, no subscriptions, no configuration rituals. Point it at the market and go.

**Three bot variants included** — The copy-trader, a standalone strategy runner, and an enhanced multi-strategy build, each on its own port so you can compare them live.

**Community-first design** — Built in the open, shaped by user feedback, and documented so anyone can extend it. Bring your ideas; the roadmap grows from the room.

## Commands

Every command is designed to feel like a conversation with the bot — short, predictable, and friendly. Type `/help` any time to see the full menu in-chat, or just start with the ones below. We keep the command surface flat and consistent across Discord and Telegram so muscle memory carries over between platforms.

### Getting Started

- `/start` — Wake the bot up and get a warm welcome with quick-start tips.
- `/purffle-copybot-rp` — Launch the main copy-trading routine (the heartbeat of the project).
- `/status` — Check that the bot is online, healthy, and synced with live market data.
- `/help` — Show the interactive command menu with short explanations for each entry.

### Elite Trader Discovery

- `/elite list` — See the current roster of elite traders the bot is mirroring.
- `/elite scan` — Trigger a fresh leaderboard scan and preview the next shortlist.
- `/elite info <trader>` — Pull a snapshot of a single trader's recent activity and metrics.
- `/elite refresh` — Re-run the selection cycle early if you want updated picks on demand.

### Consensus & Signals

- `/signals` — View the live consensus feed showing which assets the elites agree on.
- `/signals history` — Browse a timeline of past consensus events.
- `/signals detail <asset>` — Drill into one asset to see how each elite is positioned.
- `/signals threshold <count>` — Adjust how many elites must agree before a signal is flagged.

### Portfolio & Positions

- `/portfolio` — See your current paper positions at a glance.
- `/portfolio pnl` — Get a running profit-and-loss summary.
- `/portfolio export` — Send yourself a tidy snapshot of recent activity.
- `/position close <asset>` — Close a single paper position manually.
- `/position close all` — Flatten everything in one step.

### Backtesting & Strategy Lab

- `/backtest run <strategy>` — Kick off a backtest for any strategy in the library.
- `/backtest compare` — Line up all six strategies side by side.
- `/backtest report` — Fetch the latest generated report.
- `/strategy list` — Browse the six included strategies with one-line descriptions.
- `/strategy info <name>` — Read the details of a specific strategy.

### Configuration & Preferences

- `/config view` — Show your current settings in a single readable panel.
- `/config set <key> <value>` — Update a preference without leaving chat.
- `/config reset` — Restore sensible defaults if something feels off.

### Community & Support

- `/feedback` — Share what you'd like to see next; it goes straight to the.
- `/invite` — Grab a friendly prompt to bring a friend into the community.
- `/changelog` — Peek at what changed in the most recent builds.

### Handy Shortcuts

- `/quick` — A one-tap shortcut that runs the recommended flow for new users.
- `/ping` — A tiny latency check when you just want to know the bot is listening.

Every command replies with a clear, human-readable message — no wall of raw output. If something looks confusing, ask away; the community and maintainers are always happy to walk you through it.

## Configuration

Getting Purffle tuned to your taste is where the fun begins — and the good news is you don't need a single API key to get moving. Every data source the bot leans on is publicly readable, so configuration is less about credentials and more about shaping the bot's personality to match how you like to trade. Everything lives in one friendly config file at the project root, and every value ships with a sensible default so you can fire it up first and fine-tune later.

**The essentials.** Point the bot at your preferred data feed, choose how often the leaderboard scan refreshes, and pick which of the bundled strategies should be active. New to the scene? Leave the defaults alone for your first run — they're a gentle, conservative starting point the community swears by.

**Elite trader filters.** This is the heart of the copy engine. Dial in your ROI thresholds, account-value bands, and daily-return guardrails to decide exactly which top Hyperliquid traders qualify for your personal elite roster. Tighten the bands for a quieter, higher-conviction feed; loosen them to cast a wider net.

**Consensus rules.** Tell the bot how many elite traders need to agree before a signal fires, set your per-position stop-loss, and choose your position-sizing style — from cautious fixed fractions to dynamic scaling. Partial profit-taking is a toggle away, and the backtesting suite is right there to help you compare setups before committing.

**Backtesting playground.** Swap strategies, adjust parameters, and replay two years of history in minutes. The six-strategy library is fully modular, so you can inspect, remix, or slot in your own logic and see how it would have performed.

**Dashboard & persistence.** Choose your dashboard port, tweak refresh cadence, and let the SQLite layer quietly keep your full trade log and portfolio snapshots safe. Prefer a clean slate? A single flag resets the database.

**Pro tips from the community:**
- Version your config file — small tweaks are easier to compare than big rewrites.
- Change one parameter at a time and re-run the backtester; it's the fastest way to learn what actually moves the needle.
- Share your favorite configurations in the community channels — the best setups tend to come from collective tinkering.

Configuration is meant to be explored, not feared. Break things, restore defaults, experiment — the bot is built for exactly that kind of hands-on curiosity.

## FAQ

**Is Purffle Copy Trading Bot really accessible to everyone?**
Absolutely! The whole toolkit — leaderboard scanning, consensus signals, all six backtest strategies, and both standalone bot versions — is fully open to the community. No paywalls, no premium tiers, no hidden fees. Grab it, run it, tweak it.

**Do I need API keys or a paid data plan to get started?**
None at all. Purffle reads the Hyperliquid leaderboard through public on-chain data, and paper-trades against Binance spot using public endpoints. Zero configuration, zero secrets, zero subscriptions. Just install the dependencies and launch.

**How are the "elite traders" actually chosen?**
Every six hours the bot rescans the leaderboard and filters for proven, active accounts: all-time ROI of 100% or better, positive monthly returns, account values between $50K and $5M, and no freak single-day swings beyond ±20%. Five traders make the cut each cycle. It's strict on purpose — quality over quantity.

**What does "consensus" mean, and why does it matter?**
The signal engine checks each elite trader's open positions every five minutes. Only when at least two of them are long on the same coin does Purffle open a paper position. When the elites all exit, the bot exits. That agreement filter is what keeps noise and one-off gambles out of the portfolio.

**Can I try different strategies before committing to the copy-trading flow?**
That's what the backtesting suite is for. Six strategies — EMA crossover, mean reversion, momentum breakout, and more — have been tested across two years of historical data. You can compare win rates, drawdowns, and monthly returns, then pick the version that fits your risk appetite. The v1 copier, v2 strategy, and v3 enhanced builds all run side by side.

**Will this make me rich overnight?**
Let's be honest: no. Copy-trading lags by nature — you enter after the elites already hold, you trade spot instead of their leveraged perps, and today's top five might cool off tomorrow. The backtests show conservative sizing with partial profit-taking gives the best risk-adjusted results. Treat Purffle as a smart research companion, not a money printer.

**Is this real-money trading?**
No — everything runs in paper-trading mode. Positions, P&L, and portfolio snapshots are logged to SQLite so you can study performance safely. Real-money execution would need far more due diligence on your end. Always do your own research.

**The community keeps asking — can I modify the strategies?**
Yes, and we love seeing it. The strategy library is modular, the backtester is separate from the live loop, and the SQLite layer keeps everything transparent. Fork it, extend it, share what you build. Community-driven means the roadmap bends toward what you actually want.

**Something broke — where do I get help?**
Open an issue with your logs, Python version, and which bot version you were running. Screenshots and backtest reports help a lot. We're a small but active crew, and friendly bug reports get friendly fixes.

**Who maintains Purffle, and how can I contribute?**
Purffle Studios keeps the lights on, but the project grows through contributors like you. Strategy ideas, documentation polish, bug reports, feature requests — all welcome. Pull requests get reviewed with care, and every helpful hand makes the bot sharper for everyone.

## Support

We're building Purffle Copy Trading Bot in the open, and the community is the heart of it. Whether you're a seasoned Hyperliquid trader, a backtesting tinkerer, or someone who just wants to understand how consensus signals come together — you belong here.

**Ways to get involved:**

- **Share your feedback** — Ran the backtesting suite with your own parameters? Found a strategy that pairs surprisingly well with the consensus engine? Tell us. Real-world observations shape the roadmap more than anything else.
- **Suggest features** — Got an idea for a new strategy in the library, a dashboard improvement, or a smarter way to aggregate elite trader signals? Open a discussion and make your case.
- **Report issues** — If something behaves unexpectedly, let us know with as much detail as you can: which bot version, which command, what you expected versus what happened. Clear reports get fixed faster.
- **Contribute** — Pull requests are welcome, from documentation fixes to new strategy modules. Every contribution, big or small, helps the project grow.
- **Help each other** — Answer a question in the community channels, share a configuration that works for you, or walk a newcomer through their first consensus scan. That's how this stays a welcoming place.

**A few friendly notes:**

- Please search existing discussions before opening a new one — chances are someone has asked the same thing.
- Include relevant logs or command output when reporting a problem, and remember this project runs on paper trading only.
- Be kind and constructive. We're all here to learn and build together.

The Purffle project is shaped by the people who use it. Your insights, your curiosity, and your willingness to experiment are what keep it improving. Thank you for being part of this community — we're glad you're here. 💙

## License

The Purffle Copy Trading Bot is released under the MIT License — the friendliest, most community-spirited license we could pick. In plain terms: use it, modify it, remix it, ship it inside your own projects, and share your improvements with the community. All we ask is that you keep the original copyright notice and license text alongside any copy or substantial portion of the bot you redistribute.

The full MIT terms follow below.

MIT License

Copyright (c) Purffle Studios

Permission is hereby granted, without restriction, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.

A few friendly notes, because we care about this little bot and the people who tinker with it:

- **Openness is the point.** The Purffle Copy Trading Bot exists to be explored, learned from, and built upon — whether you're forking it for your own leaderboard experiments or just reading through the strategy library to understand how consensus signals come together.
- **Attribution is appreciated.** Keep the copyright line intact, and if you build something delightful on top of the bot, we'd love to hear about it in the community channels.
- **No warranty, real care.** The MIT terms are blunt about warranties, but the spirit is simple: this is a research and paper-trading tool, shared openly so the community can learn together. Understand the risks, trade responsibly, and treat the bot as a learning companion rather than a promise.
- **Community-driven growth.** Bug reports, strategy ideas, and pull requests are what keep this project improving. The license gives you the freedom to contribute — the community gives you the reason to.

Happy trading, and thanks for being part of the Purffle community.