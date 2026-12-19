# Pond Scanner Report
**Scan time:** 2026-12-19 17:06 UTC

**Flags this scan:** 7 

## 1. Funding skew (crowded positioning)
| | Perp | Annualized funding | 24h vol |
|---|---|---|---|
| 🟢 | PF_SOLUSD | +547.1% | $1,008,240 |
| 🟢 | PF_MOVRUSD | -203.2% | $523,753 |
| 🟢 | PF_MNTUSD | +73.3% | $1,114,469 |
| 🟢 | PF_SUIUSD | +33.6% | $7,218,714 |
| ⚪ | PF_XRPUSD | +16.7% | $11,252,886 |
| ⚪ | PF_RIVERUSD | -14.4% | $2,183,280 |
| ⚪ | PF_TRUMPUSD | +13.9% | $1,093,299 |
| ⚪ | PF_FETUSD | +9.6% | $23,040,748 |

_🟢 = crowd paying >30%/yr to hold a side. Historically mean-reverting; also a froth gauge. Rate math is approximate._

## 2. Cross-exchange basis (US venues)
- ⚪ **BTC** gap **0.033%** (kraken → gemini) — kraken: $47,084.00, gemini: $47,099.62
- ⚪ **ETH** gap **0.071%** (kraken → gemini) — kraken: $1,560.00, gemini: $1,561.11

_Gaps under ~0.3% are normal noise/fees. Persistent large gaps usually mean withdrawal friction somewhere — information either way._

## 3. Small-coin radar (ranks ~250-500, whale-free zone)
| Coin | Rank | Mcap | 24h vol/mcap | 24h move |
|---|---|---|---|---|
| Momentum (MMT) | #447 | $38.3M | 7.18x | +26.1% |
| Initia (INIT) | #280 | $77.9M | 1.18x | +33.0% |
| Lista DAO (LISTA) | #401 | $46.3M | 0.88x | -18.8% |

_⚠️ WATCHLIST ONLY. Volume spikes in small coins are often pumps, listings, or news. Research before touching; never a buy signal by itself._

## 4. Volatility regime (feeds your momentum bot)
- 🟢 **BTC: TRENDING** — efficiency ratio 0.36, realized vol 10d 57% vs 60d 66%
- 🔴 **ETH: CHOPPY** — efficiency ratio 0.10, realized vol 10d 67% vs 60d 69%

_TRENDING = momentum strategies feed well. CHOPPY = expect your momentum bot to sit in cash a lot (correct behavior)._

## 5. Stablecoin pegs (mechanical stress gauge)
- ⚪ **FDUSD** $0.9983 (-0.17% vs peg)
- ⚪ **USDT** $0.9994 (-0.06% vs peg)
- ⚪ **USDe** $0.9996 (-0.04% vs peg)
- ⚪ **USDC** $0.9997 (-0.03% vs peg)
- ⚪ **DAI** $1.0000 (+0.00% vs peg)
- ⚪ **PYUSD** $1.0000 (+0.00% vs peg)

_Flags at ±0.3%. Small persistent discounts = redemption friction; large = panic. Tail risk on depegs is total loss - observation, not a trade._

## 6. Volatility spike (dislocation weather siren)
- ⚪ **BTC** 24h vol 46% vs 30d norm 82% (0.6x)
- ⚪ **ETH** 24h vol 62% vs 30d norm 86% (0.7x)

_>2x = markets dislocating; spreads widen and forced flows appear. Expect the momentum bot and basis gaps to behave unusually._

## 7. Funding persistence (days each perp has stayed crowded)
| Perp | Days crowded | Funding now | Worst seen |
|---|---|---|---|
| PF_SOLUSD | 1 | +547.1% | 547.1% |
| PF_MOVRUSD | 1 | -203.2% | 203.2% |
| PF_MNTUSD | 1 | +73.3% | 73.3% |
| PF_SUIUSD | 1 | +33.6% | 33.6% |

**Resolved since last scan:** PF_RIVERUSD (crowded 2d, worst 75%)

_Persistence separates blips from durable structural payments - the raw evidence file for the funding-harvest hypothesis._

---
_All data from free public endpoints (Kraken, Coinbase, Gemini, CoinGecko). Nothing here is financial advice; flags are conditions to research, not trades to take._
