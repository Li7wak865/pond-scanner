# Pond Scanner Report
**Scan time:** 2026-12-30 19:34 UTC

**Flags this scan:** 8 

## 1. Funding skew (crowded positioning)
| | Perp | Annualized funding | 24h vol |
|---|---|---|---|
| 🟢 | PF_SOLUSD | -965.1% | $618,622 |
| 🟢 | PF_MOVRUSD | +174.9% | $2,595,761 |
| 🟢 | PF_NEARUSD | -133.9% | $5,438,570 |
| 🟢 | PF_RIVERUSD | +103.1% | $3,135,569 |
| 🟢 | PF_TRUMPUSD | +34.9% | $857,780 |
| ⚪ | PF_ZROUSD | +19.0% | $987,279 |
| ⚪ | PF_UNIUSD | -15.9% | $942,188 |
| ⚪ | PF_SUPERUSD | -14.7% | $1,983,039 |

_🟢 = crowd paying >30%/yr to hold a side. Historically mean-reverting; also a froth gauge. Rate math is approximate._

## 2. Cross-exchange basis (US venues)
- ⚪ **BTC** gap **0.028%** (gemini → coinbase) — coinbase: $48,225.42, kraken: $48,216.90, gemini: $48,211.75
- ⚪ **ETH** gap **0.036%** (gemini → kraken) — coinbase: $1,552.00, kraken: $1,552.01, gemini: $1,551.45

_Gaps under ~0.3% are normal noise/fees. Persistent large gaps usually mean withdrawal friction somewhere — information either way._

## 3. Small-coin radar (ranks ~250-500, whale-free zone)
| Coin | Rank | Mcap | 24h vol/mcap | 24h move |
|---|---|---|---|---|
| RedStone (RED) | #268 | $79.1M | 1.77x | +69.5% |
| Acurast (ACU) | #345 | $55.9M | 0.84x | +48.6% |
| Enjin Coin (ENJ) | #462 | $36.2M | 0.61x | +23.1% |

_⚠️ WATCHLIST ONLY. Volume spikes in small coins are often pumps, listings, or news. Research before touching; never a buy signal by itself._

## 4. Volatility regime (feeds your momentum bot)
- 🔴 **BTC: CHOPPY** — efficiency ratio 0.07, realized vol 10d 55% vs 60d 69%
- 🔴 **ETH: CHOPPY** — efficiency ratio 0.17, realized vol 10d 41% vs 60d 70%

_TRENDING = momentum strategies feed well. CHOPPY = expect your momentum bot to sit in cash a lot (correct behavior)._

## 5. Stablecoin pegs (mechanical stress gauge)
- ⚪ **FDUSD** $0.9975 (-0.25% vs peg)
- ⚪ **USDT** $0.9992 (-0.08% vs peg)
- ⚪ **USDe** $0.9993 (-0.07% vs peg)
- ⚪ **USDC** $0.9997 (-0.03% vs peg)
- ⚪ **DAI** $1.0000 (+0.00% vs peg)
- ⚪ **PYUSD** $1.0000 (+0.00% vs peg)

_Flags at ±0.3%. Small persistent discounts = redemption friction; large = panic. Tail risk on depegs is total loss - observation, not a trade._

## 6. Volatility spike (dislocation weather siren)
- ⚪ **BTC** 24h vol 42% vs 30d norm 77% (0.5x)
- ⚪ **ETH** 24h vol 49% vs 30d norm 79% (0.6x)

_>2x = markets dislocating; spreads widen and forced flows appear. Expect the momentum bot and basis gaps to behave unusually._

## 7. Funding persistence (days each perp has stayed crowded)
| Perp | Days crowded | Funding now | Worst seen |
|---|---|---|---|
| PF_RIVERUSD | 4 | +103.1% | 241.5% |
| PF_NEARUSD | 2 | -133.9% | 133.9% |
| PF_SOLUSD | 1 | -965.1% | 965.1% |
| PF_MOVRUSD | 1 | +174.9% | 174.9% |
| PF_TRUMPUSD | 1 | +34.9% | 34.9% |

**Resolved since last scan:** PF_UNIUSD (crowded 1d, worst 95%), PF_RAYUSD (crowded 1d, worst 41%), PF_GRASSUSD (crowded 1d, worst 33%)

_Persistence separates blips from durable structural payments - the raw evidence file for the funding-harvest hypothesis._

---
_All data from free public endpoints (Kraken, Coinbase, Gemini, CoinGecko). Nothing here is financial advice; flags are conditions to research, not trades to take._
