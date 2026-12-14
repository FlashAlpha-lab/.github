# FlashAlpha

**Real-time options exposure analytics**

The FlashAlpha API delivers institutional-grade options analytics over a simple REST interface. Compute dealer positioning, Black-Scholes greeks, implied volatility, and vol surfaces for US equities in milliseconds, computed from the full option chain when you call.

[![PyPI](https://img.shields.io/pypi/v/flashalpha)](https://pypi.org/project/flashalpha/)
[![Python](https://img.shields.io/pypi/pyversions/flashalpha)](https://pypi.org/project/flashalpha/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

---

## What the API provides

| Category | Endpoints |
|---|---|
| Exposure analytics | GEX, DEX, VEX, CHEX by strike; key levels (gamma flip, call/put walls, max pain); exposure summary |
| Market data | Stock quotes, option quotes with greeks, vol surface, option chains |
| Pricing | Black-Scholes greeks (first, second, third order), implied volatility |
| Volatility | ATM IV, skew, term structure, realized vol, IV/RV spread |
| Sizing | Kelly criterion position sizing |
| Narrative | AI-generated regime and outlook analysis |
| Historical | Point-in-time replay of the analytics at any past minute ([Historical API](https://flashalpha.com/docs/historical-api?utm_source=github&utm_medium=readme&utm_campaign=org-profile&utm_content=what-it-provides)) |

---

## Quick start

```bash
pip install flashalpha
```

This example runs on a Free key. It picks the next AAPL expiry and asks for gamma exposure by strike.

```python
from datetime import datetime, timezone
from flashalpha import FlashAlpha

fa = FlashAlpha("YOUR_API_KEY")  # Free key: flashalpha.com

# Free keys cover one expiry at a time on tracked stocks such as AAPL.
expiries = [e["expiration"] for e in fa.options("AAPL")["expirations"]]
next_expiry = next(e for e in expiries if e > datetime.now(timezone.utc).date().isoformat())

gex = fa.gex("AAPL", expiration=next_expiry)
print(f"Net GEX: ${gex['net_gex']:,.0f}")
print(f"Gamma flip: {gex['gamma_flip']} ({gex['gamma_flip_status']})")
```

### Sample response

> Sample response, trimmed. Values are illustrative, not market data. Your key returns live numbers in the same shape.

```json
{
  "symbol": "AAPL",
  "underlying_price": 250.0,
  "as_of": "2026-12-11T15:30:00Z",
  "gamma_flip": 246.5,
  "gamma_flip_status": "available",
  "net_gex": 412500000,
  "net_gex_label": "positive",
  "strikes": [
    {
      "strike": 250.0,
      "call_gex": 96400000,
      "put_gex": -42100000,
      "net_gex": 54300000,
      "call_oi": 21500,
      "put_oi": 9200,
      "call_volume": 5480,
      "put_volume": 2050,
      "call_oi_change": 1210,
      "put_oi_change": 40
    }
  ],
  "endpoint_version": "2026.12.04"
}
```

`gamma_flip` is a certified level when `gamma_flip_status` is `"available"`. A number with any other status is an unverified level, and `null` means no level was found for that chain.

---

## Free tier

5 requests a day, no credit card required. Includes single-expiry GEX, key levels, greeks, IV, and stock quotes on about 250 tracked stocks. DEX/VEX/CHEX, ETFs such as SPY and QQQ, and index symbols need Basic. GEX across all expiries and same-day (0DTE) expiries need Growth.

Get your API key at **[flashalpha.com](https://flashalpha.com/?utm_source=github&utm_medium=readme&utm_campaign=org-profile&utm_content=free-tier)**.

---

## Official repositories

| Area | Repositories |
|---|---|
| SDKs | [Python](https://github.com/FlashAlpha-lab/flashalpha-python), [JavaScript/TypeScript](https://github.com/FlashAlpha-lab/flashalpha-js), [.NET](https://github.com/FlashAlpha-lab/flashalpha-dotnet), [Java](https://github.com/FlashAlpha-lab/flashalpha-java), [Go](https://github.com/FlashAlpha-lab/flashalpha-go) |
| Historical SDKs | [Python](https://github.com/FlashAlpha-lab/flashalpha-historical-python), [JavaScript/TypeScript](https://github.com/FlashAlpha-lab/flashalpha-historical-js), [.NET](https://github.com/FlashAlpha-lab/flashalpha-historical-dotnet), [Java](https://github.com/FlashAlpha-lab/flashalpha-historical-java), [Go](https://github.com/FlashAlpha-lab/flashalpha-historical-go) |
| AI assistants and agents | [MCP server](https://github.com/FlashAlpha-lab/flashalpha-mcp), [Historical MCP](https://github.com/FlashAlpha-lab/flashalpha-historical-mcp), [LangChain tools](https://github.com/FlashAlpha-lab/langchain-flashalpha) |
| Charts and platforms | [TradingView GEX by FlashAlpha](https://github.com/FlashAlpha-lab/tradingview-gex-flashalpha), [QuantConnect LEAN data](https://github.com/FlashAlpha-lab/flashalpha-quantconnect) |
| Learn and examples | [GEX explained](https://github.com/FlashAlpha-lab/gex-explained), [0DTE options analytics](https://github.com/FlashAlpha-lab/0dte-options-analytics), [Volatility surface in Python](https://github.com/FlashAlpha-lab/volatility-surface-python), [Examples](https://github.com/FlashAlpha-lab/flashalpha-examples), [Historical backtest examples](https://github.com/FlashAlpha-lab/flashalpha-historical-examples), [Fill simulator](https://github.com/FlashAlpha-lab/flashalpha-fill-simulator), [Awesome options analytics](https://github.com/FlashAlpha-lab/awesome-options-analytics) |

**Stay safe.** Only repositories under [github.com/FlashAlpha-lab](https://github.com/FlashAlpha-lab) are official. FlashAlpha never asks you to download an archive, type an archive password, or run a program as administrator. If a repository that uses the FlashAlpha name asks you to do that, do not run it, and [report it to GitHub](https://docs.github.com/en/communities/maintaining-your-safety-on-github/reporting-abuse-or-spam#reporting-a-repository).

---

## Links

- [flashalpha.com](https://flashalpha.com/?utm_source=github&utm_medium=readme&utm_campaign=org-profile&utm_content=links): API keys, docs, pricing
- [flashalpha.com/docs](https://flashalpha.com/docs/lab-api-overview?utm_source=github&utm_medium=readme&utm_campaign=org-profile&utm_content=links): API documentation
- [PyPI: flashalpha](https://pypi.org/project/flashalpha/): Python SDK
- [TradingView GEX by FlashAlpha](https://github.com/FlashAlpha-lab/tradingview-gex-flashalpha): open-source GEX chart with call wall, put wall, gamma flip and max pain on a live candlestick chart
