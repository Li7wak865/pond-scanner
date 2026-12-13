# Pond Scanner Report
**Scan time:** 2026-12-13 21:40 UTC

**Flags this scan:** 5 

## 1. Funding skew (crowded positioning)
| | Perp | Annualized funding | 24h vol |
|---|---|---|---|
| 🟢 | PF_UNIUSD | -135.8% | $744,720 |
| 🟢 | PF_MOVRUSD | +97.8% | $543,010 |
| 🟢 | PF_RIVERUSD | +86.6% | $6,886,428 |
| 🟢 | PF_ETCUSD | -54.4% | $515,660 |
| ⚪ | PF_NEARUSD | +29.6% | $1,779,365 |
| ⚪ | PF_CFXUSD | -19.4% | $5,920,117 |
| ⚪ | PF_APTUSD | -17.0% | $556,896 |
| ⚪ | PF_KAIAUSD | -15.2% | $4,507,303 |

_🟢 = crowd paying >30%/yr to hold a side. Historically mean-reverting; also a froth gauge. Rate math is approximate._

## 2. Cross-exchange basis (US venues)
- ⚪ **BTC** gap **0.016%** (gemini → coinbase) — coinbase: $47,895.36, kraken: $47,891.90, gemini: $47,887.93
- ⚪ **ETH** gap **0.012%** (kraken → gemini) — coinbase: $1,477.07, kraken: $1,477.02, gemini: $1,477.19

_Gaps under ~0.3% are normal noise/fees. Persistent large gaps usually mean withdrawal friction somewhere — information either way._

## 3. Small-coin radar (ranks ~250-500, whale-free zone)
| Coin | Rank | Mcap | 24h vol/mcap | 24h move |
|---|---|---|---|---|
| OpenEden (EDEN) | #359 | $52.2M | 2.92x | +44.4% |

_⚠️ WATCHLIST ONLY. Volume spikes in small coins are often pumps, listings, or news. Research before touching; never a buy signal by itself._

## 4. Volatility regime (feeds your momentum bot)
- 🟢 **BTC: TRENDING** — efficiency ratio 0.40, realized vol 10d 117% vs 60d 64%
- 🟡 **ETH: MIXED** — efficiency ratio 0.31, realized vol 10d 104% vs 60d 64%

_TRENDING = momentum strategies feed well. CHOPPY = expect your momentum bot to sit in cash a lot (correct behavior)._

## 5. Stablecoin pegs (mechanical stress gauge)
- ⚪ **FDUSD** $0.9975 (-0.25% vs peg)
- ⚪ **USDT** $0.9996 (-0.04% vs peg)
- ⚪ **USDC** $0.9996 (-0.04% vs peg)
- ⚪ **USDe** $0.9997 (-0.03% vs peg)
- ⚪ **DAI** $0.9997 (-0.03% vs peg)
- ⚪ **PYUSD** $0.9999 (-0.01% vs peg)

_Flags at ±0.3%. Small persistent discounts = redemption friction; large = panic. Tail risk on depegs is total loss - observation, not a trade._

## 6. Volatility spike (dislocation weather siren)
- ⚪ **BTC** 24h vol 41% vs 30d norm 81% (0.5x)
- ⚪ **ETH** 24h vol 41% vs 30d norm 86% (0.5x)

_>2x = markets dislocating; spreads widen and forced flows appear. Expect the momentum bot and basis gaps to behave unusually._

## 7. Funding persistence (days each perp has stayed crowded)
| Perp | Days crowded | Funding now | Worst seen |
|---|---|---|---|
| PF_UNIUSD | 1 | -135.8% | 135.8% |
| PF_MOVRUSD | 1 | +97.8% | 97.8% |
| PF_RIVERUSD | 1 | +86.6% | 86.6% |
| PF_ETCUSD | 1 | -54.4% | 54.4% |

_Persistence separates blips from durable structural payments - the raw evidence file for the funding-harvest hypothesis._

---
_All data from free public endpoints (Kraken, Coinbase, Gemini, CoinGecko). Nothing here is financial advice; flags are conditions to research, not trades to take._
