# Pond Scanner Report
**Scan time:** 2026-12-04 07:56 UTC

**Flags this scan:** 9 

## 1. Funding skew (crowded positioning)
| | Perp | Annualized funding | 24h vol |
|---|---|---|---|
| 🟢 | PF_HYPEUSD | +845.7% | $980,736 |
| 🟢 | PF_UNIUSD | -76.4% | $793,477 |
| 🟢 | PF_RENDERUSD | -65.0% | $518,567 |
| 🟢 | PF_RAYUSD | +49.2% | $700,422 |
| 🟢 | PF_APEUSD | -37.3% | $5,917,559 |
| 🟢 | PF_AVAXUSD | +33.2% | $537,946 |
| ⚪ | PF_RIVERUSD | +30.0% | $5,273,152 |
| ⚪ | PF_ICPUSD | +14.1% | $734,657 |

_🟢 = crowd paying >30%/yr to hold a side. Historically mean-reverting; also a froth gauge. Rate math is approximate._

## 2. Cross-exchange basis (US venues)
- ⚪ **BTC** gap **0.085%** (coinbase → kraken) — coinbase: $50,306.24, kraken: $50,348.80, gemini: $50,330.04
- ⚪ **ETH** gap **0.039%** (kraken → coinbase) — coinbase: $1,539.53, kraken: $1,538.93, gemini: $1,539.42

_Gaps under ~0.3% are normal noise/fees. Persistent large gaps usually mean withdrawal friction somewhere — information either way._

## 3. Small-coin radar (ranks ~250-500, whale-free zone)
| Coin | Rank | Mcap | 24h vol/mcap | 24h move |
|---|---|---|---|---|
| FIGHT (FIGHT) | #433 | $40.9M | 1.67x | -25.5% |

_⚠️ WATCHLIST ONLY. Volume spikes in small coins are often pumps, listings, or news. Research before touching; never a buy signal by itself._

## 4. Volatility regime (feeds your momentum bot)
- 🟢 **BTC: TRENDING** — efficiency ratio 0.57, realized vol 10d 63% vs 60d 45%
- 🟢 **ETH: TRENDING** — efficiency ratio 0.36, realized vol 10d 29% vs 60d 52%

_TRENDING = momentum strategies feed well. CHOPPY = expect your momentum bot to sit in cash a lot (correct behavior)._

## 5. Stablecoin pegs (mechanical stress gauge)
- 🟢 **FDUSD** $0.9931 (-0.69% vs peg)
- ⚪ **USDT** $0.9986 (-0.14% vs peg)
- ⚪ **USDe** $0.9988 (-0.12% vs peg)
- ⚪ **USDC** $0.9991 (-0.09% vs peg)
- ⚪ **PYUSD** $1.0000 (-0.00% vs peg)
- ⚪ **DAI** $1.0000 (+0.00% vs peg)

_Flags at ±0.3%. Small persistent discounts = redemption friction; large = panic. Tail risk on depegs is total loss - observation, not a trade._

## 6. Volatility spike (dislocation weather siren)
- 🟢 **BTC** 24h vol 164% vs 30d norm 67% (2.5x)
- ⚪ **ETH** 24h vol 127% vs 30d norm 75% (1.7x)

_>2x = markets dislocating; spreads widen and forced flows appear. Expect the momentum bot and basis gaps to behave unusually._

## 7. Funding persistence (days each perp has stayed crowded)
| Perp | Days crowded | Funding now | Worst seen |
|---|---|---|---|
| PF_RAYUSD | 2 | +49.2% | 53.7% |
| PF_HYPEUSD | 1 | +845.7% | 845.7% |
| PF_UNIUSD | 1 | -76.4% | 76.4% |
| PF_RENDERUSD | 1 | -65.0% | 65.0% |
| PF_APEUSD | 1 | -37.3% | 37.3% |
| PF_AVAXUSD | 1 | +33.2% | 33.2% |

**Resolved since last scan:** PF_SOLUSD (crowded 3d, worst 726%), PF_RIVERUSD (crowded 3d, worst 359%), PF_TRUMPUSD (crowded 7d, worst 216%), PF_NEARUSD (crowded 2d, worst 49%)

_Persistence separates blips from durable structural payments - the raw evidence file for the funding-harvest hypothesis._

---
_All data from free public endpoints (Kraken, Coinbase, Gemini, CoinGecko). Nothing here is financial advice; flags are conditions to research, not trades to take._
