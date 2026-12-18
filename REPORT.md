# Pond Scanner Report
**Scan time:** 2026-12-18 22:00 UTC

**Flags this scan:** 7 

## 1. Funding skew (crowded positioning)
| | Perp | Annualized funding | 24h vol |
|---|---|---|---|
| 🟢 | PF_SOLUSD | -665.7% | $649,558 |
| 🟢 | PF_MOVRUSD | -73.4% | $855,076 |
| 🟢 | PF_TRUMPUSD | -65.8% | $1,093,332 |
| 🟢 | PF_NEARUSD | +46.4% | $2,309,059 |
| 🟢 | PF_FILUSD | -33.6% | $3,194,393 |
| 🟢 | PF_RIVERUSD | -33.0% | $4,074,573 |
| ⚪ | PF_UNIUSD | -19.5% | $692,164 |
| ⚪ | PF_VIRTUALUSD | -16.1% | $2,026,775 |

_🟢 = crowd paying >30%/yr to hold a side. Historically mean-reverting; also a froth gauge. Rate math is approximate._

## 2. Cross-exchange basis (US venues)
- ⚪ **BTC** gap **0.074%** (gemini → kraken) — coinbase: $45,986.79, kraken: $46,003.70, gemini: $45,969.66
- ⚪ **ETH** gap **0.037%** (coinbase → kraken) — coinbase: $1,528.63, kraken: $1,529.19, gemini: $1,528.75

_Gaps under ~0.3% are normal noise/fees. Persistent large gaps usually mean withdrawal friction somewhere — information either way._

## 3. Small-coin radar (ranks ~250-500, whale-free zone)
| Coin | Rank | Mcap | 24h vol/mcap | 24h move |
|---|---|---|---|---|
| Lista DAO (LISTA) | #379 | $50.5M | 0.96x | +25.4% |

_⚠️ WATCHLIST ONLY. Volume spikes in small coins are often pumps, listings, or news. Research before touching; never a buy signal by itself._

## 4. Volatility regime (feeds your momentum bot)
- 🟢 **BTC: TRENDING** — efficiency ratio 0.38, realized vol 10d 70% vs 60d 65%
- 🔴 **ETH: CHOPPY** — efficiency ratio 0.13, realized vol 10d 75% vs 60d 69%

_TRENDING = momentum strategies feed well. CHOPPY = expect your momentum bot to sit in cash a lot (correct behavior)._

## 5. Stablecoin pegs (mechanical stress gauge)
- ⚪ **FDUSD** $0.9980 (-0.20% vs peg)
- ⚪ **USDT** $0.9992 (-0.08% vs peg)
- ⚪ **USDe** $0.9996 (-0.04% vs peg)
- ⚪ **USDC** $0.9996 (-0.04% vs peg)
- ⚪ **PYUSD** $0.9999 (-0.01% vs peg)
- ⚪ **DAI** $0.9999 (-0.01% vs peg)

_Flags at ±0.3%. Small persistent discounts = redemption friction; large = panic. Tail risk on depegs is total loss - observation, not a trade._

## 6. Volatility spike (dislocation weather siren)
- ⚪ **BTC** 24h vol 71% vs 30d norm 82% (0.9x)
- ⚪ **ETH** 24h vol 102% vs 30d norm 86% (1.2x)

_>2x = markets dislocating; spreads widen and forced flows appear. Expect the momentum bot and basis gaps to behave unusually._

## 7. Funding persistence (days each perp has stayed crowded)
| Perp | Days crowded | Funding now | Worst seen |
|---|---|---|---|
| PF_SOLUSD | 2 | -665.7% | 820.8% |
| PF_MOVRUSD | 2 | -73.4% | 602.6% |
| PF_TRUMPUSD | 1 | -65.8% | 65.8% |
| PF_NEARUSD | 1 | +46.4% | 46.4% |
| PF_FILUSD | 1 | -33.6% | 33.6% |
| PF_RIVERUSD | 1 | -33.0% | 33.0% |

_Persistence separates blips from durable structural payments - the raw evidence file for the funding-harvest hypothesis._

---
_All data from free public endpoints (Kraken, Coinbase, Gemini, CoinGecko). Nothing here is financial advice; flags are conditions to research, not trades to take._
