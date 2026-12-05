# The Chairman — Gold Trading Agent

**An automated trading agent for gold (XAU/USD) that runs on your own MetaTrader 5.**
It watches the market on a fixed schedule, decides when there is a high-quality
opportunity, and places and manages trades for you — hands-free.

This repository is the **update feed and download point**. The application itself is
commercial software and its source is not published here.

---

## What it is

A Windows desktop application that connects to the MetaTrader 5 terminal already
installed on your machine, and trades gold through **your own broker account**. Your
money never leaves your broker: the agent only sends orders to the terminal you are
logged into, the same way you would by hand.

It is designed to be left alone. Once started, it schedules itself to run every hour,
manages open positions between runs, flattens before the weekend, and reports its own
health without being asked.

## What it is not

- Not a signal service, a copy-trading room, or a managed fund.
- Not financial advice, and not a promise of profit. Trading involves risk, and past or
  simulated results do not guarantee future results.
- Not a cloud robot. It runs on your computer or your VPS, under your control, and
  stops the moment you tell it to.

---

## Requirements

| | |
|---|---|
| Operating system | Windows 10 or 11, 64-bit |
| Platform | MetaTrader 5, installed, open and logged in |
| Account | Any broker account that trades gold (XAUUSD or your broker's equivalent) |
| Permissions | Administrator rights for installation |
| Licence | A licence key, activated once on the machine |
| Connection | The machine must stay on and online while the agent works — a VPS is ideal |

MetaTrader 5 needs **Allow algorithmic trading** and **Allow DLL imports** enabled once
(Tools → Options → Experts), and the Algo Trading button in the toolbar switched on.
Help → Getting started inside the application shows this with screenshots.

---

## What it does

**Reads several timeframes together.** It studies more than one timeframe and acts in
the direction of the dominant higher-timeframe trend, instead of reacting to a single
candle.

**Runs a portfolio of strategies, not one setup.** A curated set of complementary
strategies — trend, breakout, pullback, support/resistance — each matched to the market
conditions it performs best in. Their sizing is weighted automatically by how each has
been behaving.

**Filters for quality before it trades.** Every candidate must pass volatility,
trend-alignment, spread and risk checks. Weak or conflicting signals are skipped and
the reason is written down, so a quiet day is a decision, not a failure.

**Sizes and protects every position.** A fixed percentage of your live balance risked
per trade, automatic lot sizing from your broker's real contract specification,
stop-loss and take-profit on every order, and a trailing safety line as a trade matures.

**Knows about the calendar.** It holds off around high-impact news and closes positions
before the weekend, so an open trade is not left exposed to the Monday gap.

**Understands prop accounts.** An optional prop-firm mode adds daily-loss and stop-out
protection and sizes within funded-account rules. The funded size is detected
automatically.

**Calibrates itself to your broker.** It detects your broker's gold symbol, and measures
real spread and commission from your own account rather than assuming them.

**Watches its own health.** A built-in health check tests the licence, MetaTrader, the
gold symbol, market data, the schedule and the last run, and tells you how to fix
anything it finds. A nightly self-check runs on its own, and if the agent hits a real
problem a diagnostic report is sent to support automatically so it can be fixed before
you have to chase it.

**Keeps an honest record.** Every run, signal, rejection, order and start/stop is logged
with its time in both local time and UTC and the version that produced it.

---

## The window

| Tab | What you do there |
|---|---|
| **Account** | MetaTrader path, licence key, risk per trade, gold symbol, spread/commission, prop-firm mode — and Start / Pause / Stop |
| **Status** | Account, licence and engine health at a glance |
| **Monitoring** | Signals, rejections and decisions, with the reason for each |
| **Logs** | Full run-by-run detail |
| **Strategy Maker** | Describe a setup in plain words, back-test it, and save it. Available on a purchased licence |
| **Updates** | Check, download and install new versions; report a problem to support |

---

## Getting started

1. **Install.** Run the installer and accept the agreement. The application installs to
   Program Files with a desktop shortcut. Your settings, licence and history survive
   every update.
2. **Open MetaTrader 5** and leave it open, logged in, with a gold chart running.
3. **Account tab.** Point to `terminal64.exe` and press **Check** — it turns green and
   fills in your balance. Paste your licence key and press **Check licence**. Set your
   risk per trade (default 1.0%). Leave the gold symbol blank for automatic detection,
   and leave spread and commission blank with **Auto-calibrate** ticked if you do not
   know them — the first trade measures them.
4. **Press Start.** The agent saves and locks your settings, schedules itself to run
   every hour, and runs one cycle immediately. The light turns green.
5. **Watch it work** on the Status, Monitoring and Logs tabs.

Your three controls, at any time:

- **Start** — run and schedule the agent.
- **Pause** — take no new trades, keep managing the open ones.
- **Stop** — turn everything off and unlock the settings.

Help → Getting started inside the application has the same steps with screenshots.

---

## Updates

The application checks this repository's **Releases** by itself and offers the update
in-app: new version, changelog, download size and a progress bar. You never need to
download anything here by hand.

Before installing, it verifies the installer against a published SHA-256 checksum, and
it installs only while **no position is open** — otherwise it keeps the file and waits
until trading is idle. On the Updates tab you can also tick **Install updates
automatically**, and each new release is then downloaded and installed on its own;
Windows still asks you to approve the installer.

### Release convention

- **Tag** = version, e.g. `v1.4.0`
- **Title and body** = the changelog shown inside the application
- **Assets**
  - `TheChairman-Setup-x.y.z.exe` — the installer the application downloads and runs
  - `SHA256SUMS.txt` — the checksums it verifies before installing

---

## Licence and privacy

The agent is licensed per machine. A key is activated once and tied to the computer it
runs on; if you change computers, support can release it for you.

Diagnostic reports and the licence check send your licence key, application version,
account number, broker, operating system and recent log entries so that support can
diagnose problems and verify your licence. They never send your broker password or
investor password, and they never move money. The full terms, including the risk
disclosure, are in the licence agreement shown during installation and installed
alongside the application.

---

## Risk disclosure

Trading leveraged instruments such as gold carries a high level of risk and can result
in the loss of all of your capital. The Chairman executes a disciplined strategy on your
behalf; it does not predict the market and it cannot prevent losses. Nothing in this
software or its documentation is financial advice or a recommendation. You remain
responsible for the settings you choose, including your risk per trade. Use only capital
you can afford to lose.

---

## Support

- **support@VTChairman.com** · **info@VTChairman.com**
- Telegram **@VTCHAIRMAN**
- Inside the application: **Updates → Report a problem** (you can attach a screenshot)
