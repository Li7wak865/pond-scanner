# Pond Scanner Report
**Scan time:** 2026-12-07 08:15 UTC

**Flags this scan:** 9 

## 1. Funding skew (crowded positioning)
| | Perp | Annualized funding | 24h vol |
|---|---|---|---|
| 🟢 | PF_SOLUSD | -727.7% | $856,280 |
| 🟢 | PF_RIVERUSD | -196.8% | $1,947,764 |
| 🟢 | PF_RAYUSD | +61.5% | $1,493,392 |
| 🟢 | PF_NEARUSD | -40.5% | $2,328,670 |
| 🟢 | PF_STRKUSD | -37.3% | $284,902,286 |
| ⚪ | PF_DOTUSD | -22.1% | $1,891,378 |
| ⚪ | PF_ALGOUSD | -17.9% | $30,266,089 |
| ⚪ | PF_WLDUSD | -16.1% | $2,958,520 |

_🟢 = crowd paying >30%/yr to hold a side. Historically mean-reverting; also a froth gauge. Rate math is approximate._

## 2. Cross-exchange basis (US venues)
- ⚪ **BTC** gap **0.028%** (kraken → gemini) — coinbase: $48,112.22, kraken: $48,106.20, gemini: $48,119.45
- ⚪ **ETH** gap **0.015%** (coinbase → gemini) — coinbase: $1,495.66, kraken: $1,495.77, gemini: $1,495.89

_Gaps under ~0.3% are normal noise/fees. Persistent large gaps usually mean withdrawal friction somewhere — information either way._

## 3. Small-coin radar (ranks ~250-500, whale-free zone)
| Coin | Rank | Mcap | 24h vol/mcap | 24h move |
|---|---|---|---|---|
| Power Protocol (POWER) | #471 | $34.9M | 3.49x | +113.5% |
| Aztec (AZTEC) | #393 | $46.0M | 1.30x | +65.1% |
| HeyElsa (ELSA) | #489 | $33.0M | 0.78x | +26.7% |

_⚠️ WATCHLIST ONLY. Volume spikes in small coins are often pumps, listings, or news. Research before touching; never a buy signal by itself._

## 4. Volatility regime (feeds your momentum bot)
- 🟢 **BTC: TRENDING** — efficiency ratio 0.48, realized vol 10d 116% vs 60d 60%
- 🟢 **ETH: TRENDING** — efficiency ratio 0.35, realized vol 10d 99% vs 60d 63%

_TRENDING = momentum strategies feed well. CHOPPY = expect your momentum bot to sit in cash a lot (correct behavior)._

## 5. Stablecoin pegs (mechanical stress gauge)
- 🟢 **FDUSD** $0.9956 (-0.44% vs peg)
- ⚪ **USDT** $0.9995 (-0.05% vs peg)
- ⚪ **USDe** $0.9995 (-0.05% vs peg)
- ⚪ **USDC** $0.9997 (-0.03% vs peg)
- ⚪ **DAI** $1.0000 (-0.00% vs peg)
- ⚪ **PYUSD** $1.0000 (+0.00% vs peg)

_Flags at ±0.3%. Small persistent discounts = redemption friction; large = panic. Tail risk on depegs is total loss - observation, not a trade._

## 6. Volatility spike (dislocation weather siren)
- ⚪ **BTC** 24h vol 95% vs 30d norm 77% (1.2x)
- ⚪ **ETH** 24h vol 73% vs 30d norm 85% (0.9x)

_>2x = markets dislocating; spreads widen and forced flows appear. Expect the momentum bot and basis gaps to behave unusually._

## 7. Funding persistence (days each perp has stayed crowded)
| Perp | Days crowded | Funding now | Worst seen |
|---|---|---|---|
| PF_RIVERUSD | 4 | -196.8% | 200.1% |
| PF_SOLUSD | 3 | -727.7% | 727.7% |
| PF_RAYUSD | 2 | +61.5% | 189.0% |
| PF_NEARUSD | 2 | -40.5% | 55.3% |
| PF_STRKUSD | 1 | -37.3% | 37.3% |

_Persistence separates blips from durable structural payments - the raw evidence file for the funding-harvest hypothesis._

---
_All data from free public endpoints (Kraken, Coinbase, Gemini, CoinGecko). Nothing here is financial advice; flags are conditions to research, not trades to take._
