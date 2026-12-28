# Pond Scanner Report
**Scan time:** 2026-12-28 06:38 UTC

**Flags this scan:** 5 

## 1. Funding skew (crowded positioning)
| | Perp | Annualized funding | 24h vol |
|---|---|---|---|
| 🟢 | PF_RIVERUSD | +162.6% | $3,246,245 |
| 🟢 | PF_MOVRUSD | +40.9% | $2,435,849 |
| 🟢 | PF_NEARUSD | -35.1% | $1,902,584 |
| ⚪ | PF_DOTUSD | -13.8% | $5,304,851 |
| ⚪ | PF_TIAUSD | -13.3% | $1,419,686 |
| ⚪ | PF_ZROUSD | -8.3% | $929,136 |
| ⚪ | PF_FARTCOINUSD | -7.5% | $4,201,452 |
| ⚪ | PF_PONSUSD | +6.3% | $2,085,210 |

_🟢 = crowd paying >30%/yr to hold a side. Historically mean-reverting; also a froth gauge. Rate math is approximate._

## 2. Cross-exchange basis (US venues)
- ⚪ **BTC** gap **0.026%** (gemini → kraken) — coinbase: $48,284.59, kraken: $48,285.50, gemini: $48,273.09
- ⚪ **ETH** gap **0.147%** (coinbase → gemini) — coinbase: $1,552.12, kraken: $1,552.55, gemini: $1,554.40

_Gaps under ~0.3% are normal noise/fees. Persistent large gaps usually mean withdrawal friction somewhere — information either way._

## 3. Small-coin radar (ranks ~250-500, whale-free zone)
| Coin | Rank | Mcap | 24h vol/mcap | 24h move |
|---|---|---|---|---|
| HOME (HOME) | #417 | $41.0M | 1.61x | +24.9% |

_⚠️ WATCHLIST ONLY. Volume spikes in small coins are often pumps, listings, or news. Research before touching; never a buy signal by itself._

## 4. Volatility regime (feeds your momentum bot)
- 🔴 **BTC: CHOPPY** — efficiency ratio 0.04, realized vol 10d 58% vs 60d 69%
- 🔴 **ETH: CHOPPY** — efficiency ratio 0.17, realized vol 10d 44% vs 60d 69%

_TRENDING = momentum strategies feed well. CHOPPY = expect your momentum bot to sit in cash a lot (correct behavior)._

## 5. Stablecoin pegs (mechanical stress gauge)
- 🟢 **FDUSD** $0.9955 (-0.45% vs peg)
- ⚪ **USDT** $0.9993 (-0.07% vs peg)
- ⚪ **PYUSD** $0.9997 (-0.03% vs peg)
- ⚪ **USDC** $0.9997 (-0.03% vs peg)
- ⚪ **USDe** $0.9998 (-0.02% vs peg)
- ⚪ **DAI** $1.0000 (+0.00% vs peg)

_Flags at ±0.3%. Small persistent discounts = redemption friction; large = panic. Tail risk on depegs is total loss - observation, not a trade._

## 6. Volatility spike (dislocation weather siren)
- ⚪ **BTC** 24h vol 38% vs 30d norm 77% (0.5x)
- ⚪ **ETH** 24h vol 42% vs 30d norm 80% (0.5x)

_>2x = markets dislocating; spreads widen and forced flows appear. Expect the momentum bot and basis gaps to behave unusually._

## 7. Funding persistence (days each perp has stayed crowded)
| Perp | Days crowded | Funding now | Worst seen |
|---|---|---|---|
| PF_MOVRUSD | 3 | +40.9% | 292.7% |
| PF_RIVERUSD | 2 | +162.6% | 162.6% |
| PF_NEARUSD | 2 | -35.1% | 49.8% |

**Resolved since last scan:** PF_SOLUSD (crowded 2d, worst 749%), PF_UNIUSD (crowded 2d, worst 46%)

_Persistence separates blips from durable structural payments - the raw evidence file for the funding-harvest hypothesis._

---
_All data from free public endpoints (Kraken, Coinbase, Gemini, CoinGecko). Nothing here is financial advice; flags are conditions to research, not trades to take._
