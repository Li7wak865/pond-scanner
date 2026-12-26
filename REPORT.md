# Pond Scanner Report
**Scan time:** 2026-12-26 13:06 UTC

**Flags this scan:** 4 

## 1. Funding skew (crowded positioning)
| | Perp | Annualized funding | 24h vol |
|---|---|---|---|
| 🟢 | PF_SOLUSD | +146.1% | $856,794 |
| 🟢 | PF_RIVERUSD | +107.3% | $1,324,517 |
| 🟢 | PF_MOVRUSD | +74.5% | $1,836,153 |
| ⚪ | PF_NEARUSD | -22.2% | $1,099,150 |
| ⚪ | PF_DOTUSD | -17.2% | $5,262,283 |
| ⚪ | PF_ONDOUSD | -16.1% | $8,361,768 |
| ⚪ | PF_SUPERUSD | -13.0% | $1,562,088 |
| ⚪ | PF_TIAUSD | -10.6% | $2,151,617 |

_🟢 = crowd paying >30%/yr to hold a side. Historically mean-reverting; also a froth gauge. Rate math is approximate._

## 2. Cross-exchange basis (US venues)
- ⚪ **BTC** gap **0.009%** (coinbase → gemini) — coinbase: $49,247.19, kraken: $49,250.10, gemini: $49,251.44
- ⚪ **ETH** gap **0.034%** (coinbase → gemini) — coinbase: $1,575.27, kraken: $1,575.28, gemini: $1,575.80

_Gaps under ~0.3% are normal noise/fees. Persistent large gaps usually mean withdrawal friction somewhere — information either way._

## 3. Small-coin radar (ranks ~250-500, whale-free zone)
| Coin | Rank | Mcap | 24h vol/mcap | 24h move |
|---|---|---|---|---|
| SPACE ID (ID) | #438 | $39.0M | 0.81x | +32.9% |

_⚠️ WATCHLIST ONLY. Volume spikes in small coins are often pumps, listings, or news. Research before touching; never a buy signal by itself._

## 4. Volatility regime (feeds your momentum bot)
- 🔴 **BTC: CHOPPY** — efficiency ratio 0.12, realized vol 10d 56% vs 60d 69%
- 🔴 **ETH: CHOPPY** — efficiency ratio 0.20, realized vol 10d 58% vs 60d 70%

_TRENDING = momentum strategies feed well. CHOPPY = expect your momentum bot to sit in cash a lot (correct behavior)._

## 5. Stablecoin pegs (mechanical stress gauge)
- ⚪ **FDUSD** $0.9978 (-0.22% vs peg)
- ⚪ **USDT** $0.9993 (-0.07% vs peg)
- ⚪ **USDe** $0.9995 (-0.05% vs peg)
- ⚪ **USDC** $0.9997 (-0.03% vs peg)
- ⚪ **PYUSD** $0.9997 (-0.03% vs peg)
- ⚪ **DAI** $1.0000 (-0.00% vs peg)

_Flags at ±0.3%. Small persistent discounts = redemption friction; large = panic. Tail risk on depegs is total loss - observation, not a trade._

## 6. Volatility spike (dislocation weather siren)
- ⚪ **BTC** 24h vol 44% vs 30d norm 78% (0.6x)
- ⚪ **ETH** 24h vol 44% vs 30d norm 81% (0.5x)

_>2x = markets dislocating; spreads widen and forced flows appear. Expect the momentum bot and basis gaps to behave unusually._

## 7. Funding persistence (days each perp has stayed crowded)
| Perp | Days crowded | Funding now | Worst seen |
|---|---|---|---|
| PF_SOLUSD | 3 | +146.1% | 804.6% |
| PF_RIVERUSD | 3 | +107.3% | 177.9% |
| PF_MOVRUSD | 1 | +74.5% | 74.5% |

_Persistence separates blips from durable structural payments - the raw evidence file for the funding-harvest hypothesis._

---
_All data from free public endpoints (Kraken, Coinbase, Gemini, CoinGecko). Nothing here is financial advice; flags are conditions to research, not trades to take._
