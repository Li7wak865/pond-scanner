# Pond Scanner Report
**Scan time:** 2026-12-18 05:25 UTC

**Flags this scan:** 6 

## 1. Funding skew (crowded positioning)
| | Perp | Annualized funding | 24h vol |
|---|---|---|---|
| 🟢 | PF_MOVRUSD | -602.6% | $1,427,340 |
| 🟢 | PF_HYPEUSD | -465.3% | $561,319 |
| 🟢 | PF_SOLUSD | +419.2% | $732,668 |
| 🟢 | PF_RIVERUSD | -77.2% | $6,605,416 |
| 🟢 | PF_MNTUSD | +46.1% | $788,267 |
| ⚪ | PF_PONSUSD | -19.1% | $3,654,930 |
| ⚪ | PF_NEARUSD | +10.6% | $2,280,798 |
| ⚪ | PF_EIGENUSD | +9.4% | $2,602,581 |

_🟢 = crowd paying >30%/yr to hold a side. Historically mean-reverting; also a froth gauge. Rate math is approximate._

## 2. Cross-exchange basis (US venues)
- ⚪ **BTC** gap **0.018%** (gemini → coinbase) — coinbase: $44,504.02, kraken: $44,500.70, gemini: $44,496.17
- ⚪ **ETH** gap **0.023%** (kraken → gemini) — coinbase: $1,422.15, kraken: $1,422.12, gemini: $1,422.45

_Gaps under ~0.3% are normal noise/fees. Persistent large gaps usually mean withdrawal friction somewhere — information either way._

## 3. Small-coin radar (ranks ~250-500, whale-free zone)
| Coin | Rank | Mcap | 24h vol/mcap | 24h move |
|---|---|---|---|---|
| Initia (INIT) | #348 | $54.5M | 1.60x | +19.9% |

_⚠️ WATCHLIST ONLY. Volume spikes in small coins are often pumps, listings, or news. Research before touching; never a buy signal by itself._

## 4. Volatility regime (feeds your momentum bot)
- 🟢 **BTC: TRENDING** — efficiency ratio 0.43, realized vol 10d 67% vs 60d 65%
- 🟡 **ETH: MIXED** — efficiency ratio 0.26, realized vol 10d 66% vs 60d 67%

_TRENDING = momentum strategies feed well. CHOPPY = expect your momentum bot to sit in cash a lot (correct behavior)._

## 5. Stablecoin pegs (mechanical stress gauge)
- ⚪ **FDUSD** $0.9976 (-0.24% vs peg)
- ⚪ **USDT** $0.9989 (-0.11% vs peg)
- ⚪ **USDe** $0.9991 (-0.09% vs peg)
- ⚪ **USDC** $0.9994 (-0.06% vs peg)
- ⚪ **DAI** $0.9998 (-0.02% vs peg)
- ⚪ **PYUSD** $0.9999 (-0.01% vs peg)

_Flags at ±0.3%. Small persistent discounts = redemption friction; large = panic. Tail risk on depegs is total loss - observation, not a trade._

## 6. Volatility spike (dislocation weather siren)
- ⚪ **BTC** 24h vol 72% vs 30d norm 82% (0.9x)
- ⚪ **ETH** 24h vol 90% vs 30d norm 85% (1.1x)

_>2x = markets dislocating; spreads widen and forced flows appear. Expect the momentum bot and basis gaps to behave unusually._

## 7. Funding persistence (days each perp has stayed crowded)
| Perp | Days crowded | Funding now | Worst seen |
|---|---|---|---|
| PF_MOVRUSD | 2 | -602.6% | 602.6% |
| PF_SOLUSD | 2 | +419.2% | 820.8% |
| PF_HYPEUSD | 1 | -465.3% | 465.3% |
| PF_RIVERUSD | 1 | -77.2% | 77.2% |
| PF_MNTUSD | 1 | +46.1% | 46.1% |

**Resolved since last scan:** PF_NEARUSD (crowded 3d, worst 81%), PF_TRUMPUSD (crowded 2d, worst 42%)

_Persistence separates blips from durable structural payments - the raw evidence file for the funding-harvest hypothesis._

---
_All data from free public endpoints (Kraken, Coinbase, Gemini, CoinGecko). Nothing here is financial advice; flags are conditions to research, not trades to take._
