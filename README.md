# Reamer Research

Reamer Research is an AI-driven research, backtesting, and live trading
workstation built on a high-performance C++ core. Describe a strategy in
plain English, and your AI agent writes it, backtests it and shows you every
trade.

**[Website](https://reamerlabs.com/products/reamer-research)** ·
**[Tour](https://reamerlabs.com/tour)** ·
**[App docs](https://reamerlabs.com/docs/research-app)** ·
**[PyPI](https://pypi.org/project/reamer-research/)** ·
**[Examples](https://github.com/reamerlabs/reamer-research-examples)** ·
**[Pricing](https://reamerlabs.com/pricing)**

Linux x86-64 · macOS on Apple silicon · Windows x64 · Python 3.10+

![One request: the agent writes a moving-average strategy, backtests it and opens its trades](https://media.reamerlabs.com/research-5/hero.gif)

## Install

```bash
uv tool install reamer-research
reamer-research
```

No uv yet? [Install uv](https://docs.astral.sh/uv/getting-started/installation/)
first, or use `pipx install reamer-research`. The app opens in your browser and runs on your own computer. A new
workspace starts with a sample 5-minute bar file, so the first backtest
needs no data of your own. No key and no sign-up: without a licence it runs
in Evaluation Mode.

## Your agent, your sign-in

You chat with the AI coding agent you already use, on its own sign-in or an
API key kept in your system keychain. The app pays for no model usage, and
your prompts, strategies and keys stay on your computer.

| Agent | Sign-in or key |
|---|---|
| Claude Code (default) | `claude`, or an Anthropic API key |
| Codex CLI | `codex login`, or an OpenAI API key |
| Gemini CLI | `gemini`, or a Gemini API key |
| Cursor CLI | `cursor-agent login`, or a Cursor API key |
| OpenCode | `opencode auth login`, or a key for the model's provider |

By default the app asks before every file edit and every backtest. The agent
gets file tools inside the workspace, the backtest engine and the analysis
kernel, and no shell.

## Six tabs

| Tab | Shows |
|---|---|
| Strategy | The strategy files your agent writes: plain Python in your own folder. |
| Data | Your bar files with a preview. Ask for bars and your agent downloads them from your Alpaca or Databento account or a MetaTrader 5 terminal on Windows, or drop in your own CSV files. |
| Analysis | Python cells with numpy, pandas and matplotlib in a persistent kernel. |
| Backtest | Metric tiles, every metric, rejected orders with their reasons, closed trades and Monte Carlo. Every order fills tick by tick on a seeded path inside each bar, with spread, slippage, commission and swap; a fixed seed gives byte-identical results. |
| Trade diagnostics | The equity curve, the drawdown and every closed trade on its own chart, with entry, exit, stop and target. |
| Live | One strategy on any number of symbols at Alpaca, a crypto exchange through ccxt or a MetaTrader 5 broker on Windows, paper or live, under limits you set, with loss stops and a kill switch. |

![Every trade on its own chart, with entry, exit, stop and target](https://media.reamerlabs.com/research-5/diagnostics.gif)

**Use live trading with caution. Any losses from faulty functionality are
the user's responsibility.** Only your click starts
a run: real money takes the account id typed in, a max notional and a max
position, and your agent cannot start, confirm or stop a run.

## Evaluation Mode and pricing

Without a licence, each backtest runs on one ticker over at most 30 days or
50,000 bars, whichever comes first, and live trading is off. A run past a
limit stops with a message that names the limit.

A [Reamer Research licence](https://reamerlabs.com/pricing) is $20 per seat
per month, cancel any time, and removes every limit. Click **Get Licence**
in the app to buy one there.

## Compared with other platforms

- [Reamer Research and QuantConnect](https://reamerlabs.com/vs/quantconnect)
- [Reamer Research and AmiBroker](https://reamerlabs.com/vs/amibroker)
- [Reamer Research and MultiCharts](https://reamerlabs.com/vs/multicharts)
- [Reamer Research and Wealth-Lab](https://reamerlabs.com/vs/wealthlab)

## For quants who code

The same C++ core is a Python package and a one-header C++ wrapper, for
scripts and pipelines of your own:

```bash
pip install reamer-py
```

The C++ header and library, and the `reamer-license` tool for activating a
licence outside the app, come in the kit. The links below always serve the
latest release, straight from Reamer Labs. No key and no sign-up.

| Platform | Kit |
|---|---|
| Linux x86-64 | [Download the Linux kit](https://licenses.reamerlabs.com/evaluation/research/linux_x86_64) |
| macOS 11 or later, Apple silicon | [Download the macOS kit](https://licenses.reamerlabs.com/evaluation/research/macosx_11_0_arm64) |
| Windows x64 | [Download the Windows kit](https://licenses.reamerlabs.com/evaluation/research/win_amd64) |

Every file, with its SHA-256 checksum and signature, is listed at
[licenses.reamerlabs.com/evaluation/research](https://licenses.reamerlabs.com/evaluation/research).

### A strategy

ATR band reversion with a take profit and a stop loss on every entry, on
the sample bars from the examples repository:

```bash
curl -LO https://raw.githubusercontent.com/reamerlabs/reamer-research-examples/main/python/sample_data/AAPL.csv
```

```python
import numpy as np
import reamer_research as rr

def on_bar(d):
    c, h, l = d.close, d.high[1:], d.low[1:]
    if c[0] == 0: return                       # warm-up: the window is still filling
    atr = (np.maximum(h, c[:-1]) - np.minimum(l, c[:-1])).mean()
    mid, px = c.mean(), c[-1]
    if d.position() == 0 and px < mid - 2 * atr:
        return rr.buy_market(10, take_profit=mid, stop_loss=px - 2 * atr)
    if d.position() == 0 and px > mid + 2 * atr:
        return rr.sell_market(10, take_profit=mid, stop_loss=px + 2 * atr)

print(rr.backtest(on_bar, "AAPL.csv", lookback=20, open_viewer=True))
```

A strategy can also be a class or an object with `on_bar`. The same
strategy in C++20:

```cpp
#include <reamer_research.hpp>
#include <algorithm>
#include <iostream>
namespace rr = reamer_research;

int main() {
  auto r = rr::backtest([](rr::Data& d) {
    auto c = d.close(), h = d.high(), l = d.low();
    if (c[0] == 0) return;                // warm-up: the window is still filling
    double atr = 0;
    for (size_t i = 1; i < c.size(); ++i)
      atr += std::max(h[i], c[i - 1]) - std::min(l[i], c[i - 1]);
    atr /= double(c.size() - 1);
    double mid = c.mean(), px = c.back();
    if (d.position() == 0 && px < mid - 2 * atr) d.buy_market(10).bracket(mid, px - 2 * atr);
    if (d.position() == 0 && px > mid + 2 * atr) d.sell_market(10).bracket(mid, px + 2 * atr);
  }, "AAPL.csv", {.lookback = 20, .open_viewer = true});
  std::cout << r << '\n';
}
```

```bash
c++ -std=c++20 -O2 atr.cpp -I$KIT/include -L$KIT/lib -lreamer_research -Wl,-rpath,$KIT/lib -o atr
```

CMake `find_package(ReamerResearch)` and pkg-config `reamer-research` also work.

### Library features

| Area | Feature |
|---|---|
| Languages | Python (`pip install reamer-py`), one C++20 header, and a stable C ABI for Rust, Go, Julia, C# or any language that calls C. |
| Data | CSV, pandas DataFrames, NumPy arrays and memory-mapped `.bin` files. Bars of any type: time, tick, volume, dollar or your own rule. Multi-ticker on one clock. Alpaca, Databento and MetaTrader 5 (Windows) fetchers. |
| Execution | Market, limit and stop orders, brackets, time in force. Spread, slippage, commission, swap and margin per ticker, under a [public execution spec](https://reamerlabs.com/docs/execution-spec). |
| Results | Visual trade diagnostics, a JSON report with 31 metrics, Monte Carlo, byte-identical runs for the same seed. |
| Live | The relay sends the orders `on_bar` returns to a receiver with brokers for Alpaca, ccxt and MetaTrader 5 on Windows ([live trading](https://reamerlabs.com/docs/research-live)). |

### Speed

In [What a Backtest Costs](https://reamerlabs.com/papers/what-a-backtest-costs.pdf),
on one AMD EPYC 9575F with Reamer Research 4.6.0, one 500,000-bar backtest
of a 20-bar breakout took 3.38 s from Python and 0.36 s from C++. On the
same strategy and data, Backtrader took 15.04 s, QuantConnect LEAN
22.10 s and NautilusTrader 76.85 s as installed. Every runner and the raw
results are in the
[benchmark repository](https://github.com/reamerlabs/research-engine-benchmark).

### Porting from another engine

- [From Backtrader](https://reamerlabs.com/faq/port-backtrader-strategy)
- [From NautilusTrader](https://reamerlabs.com/faq/port-nautilustrader-strategy)
- [From QuantConnect LEAN](https://reamerlabs.com/faq/port-quantconnect-lean-algorithm)

To backtest with the C++ core from Claude Desktop, Cursor or another MCP
client, see the [MCP server](https://github.com/reamerlabs/reamer-research-mcp).

## Licence

This repository holds documentation only. Reamer Research is commercial
software under the Reamer Labs Software License Agreement, `LICENSE.txt` in
each kit and wheel, whose Section 2B grants Evaluation Mode without payment
or a key. Install it only from PyPI
([reamer-research](https://pypi.org/project/reamer-research/),
[reamer-py](https://pypi.org/project/reamer-py/)), the links above or
[reamerlabs.com/download](https://reamerlabs.com/download). Terms:
[reamerlabs.com/terms](https://reamerlabs.com/terms).

## Support

Bug reports, questions and feature requests: open an
[issue](https://github.com/reamerlabs/reamer-research/issues), or ask your
agent in the app to draft one for you. Licence keys, billing and anything
private: support@reamerlabs.com, answered on a best-effort basis. All
Reamer Labs repositories: [github.com/reamerlabs](https://github.com/reamerlabs).
