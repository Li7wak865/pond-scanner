# Pond Scanner Report
**Scan time:** 2026-12-24 13:55 UTC

**Flags this scan:** 9 

## 1. Funding skew (crowded positioning)
| | Perp | Annualized funding | 24h vol |
|---|---|---|---|
| 🟢 | PF_RIVERUSD | +177.9% | $2,409,538 |
| 🟢 | PF_MOVRUSD | +151.8% | $1,824,779 |
| 🟢 | PF_NEARUSD | +68.5% | $1,731,192 |
| 🟢 | PF_UNIUSD | -37.9% | $811,704 |
| 🟢 | PF_ZIGUSD | +36.8% | $1,535,180 |
| ⚪ | PF_ZROUSD | +15.8% | $583,048 |
| ⚪ | PF_XRPUSD | +11.9% | $10,119,854 |
| ⚪ | PF_BATUSD | -8.7% | $1,818,465 |

_🟢 = crowd paying >30%/yr to hold a side. Historically mean-reverting; also a froth gauge. Rate math is approximate._

## 2. Cross-exchange basis (US venues)
- ⚪ **BTC** gap **0.028%** (gemini → kraken) — coinbase: $48,611.56, kraken: $48,619.90, gemini: $48,606.14
- ⚪ **ETH** gap **0.022%** (kraken → gemini) — coinbase: $1,566.07, kraken: $1,565.98, gemini: $1,566.33

_Gaps under ~0.3% are normal noise/fees. Persistent large gaps usually mean withdrawal friction somewhere — information either way._

## 3. Small-coin radar (ranks ~250-500, whale-free zone)
| Coin | Rank | Mcap | 24h vol/mcap | 24h move |
|---|---|---|---|---|
| o1.exchange (O) | #476 | $34.5M | 3.52x | +24.1% |
| MetaDAO (META) | #309 | $65.8M | 1.11x | +60.5% |
| CTC (CTC) | #381 | $48.6M | 0.64x | +23.2% |
| SkyAI (SKYAI) | #256 | $85.8M | 0.58x | -27.5% |

_⚠️ WATCHLIST ONLY. Volume spikes in small coins are often pumps, listings, or news. Research before touching; never a buy signal by itself._

## 4. Volatility regime (feeds your momentum bot)
- 🔴 **BTC: CHOPPY** — efficiency ratio 0.11, realized vol 10d 58% vs 60d 69%
- 🔴 **ETH: CHOPPY** — efficiency ratio 0.17, realized vol 10d 60% vs 60d 70%

_TRENDING = momentum strategies feed well. CHOPPY = expect your momentum bot to sit in cash a lot (correct behavior)._

## 5. Stablecoin pegs (mechanical stress gauge)
- ⚪ **FDUSD** $0.9976 (-0.24% vs peg)
- ⚪ **USDT** $0.9993 (-0.07% vs peg)
- ⚪ **USDe** $0.9996 (-0.04% vs peg)
- ⚪ **USDC** $0.9998 (-0.02% vs peg)
- ⚪ **PYUSD** $1.0000 (-0.00% vs peg)
- ⚪ **DAI** $1.0000 (+0.00% vs peg)

_Flags at ±0.3%. Small persistent discounts = redemption friction; large = panic. Tail risk on depegs is total loss - observation, not a trade._

## 6. Volatility spike (dislocation weather siren)
- ⚪ **BTC** 24h vol 32% vs 30d norm 78% (0.4x)
- ⚪ **ETH** 24h vol 41% vs 30d norm 81% (0.5x)

_>2x = markets dislocating; spreads widen and forced flows appear. Expect the momentum bot and basis gaps to behave unusually._

## 7. Funding persistence (days each perp has stayed crowded)
| Perp | Days crowded | Funding now | Worst seen |
|---|---|---|---|
| PF_NEARUSD | 3 | +68.5% | 132.4% |
| PF_MOVRUSD | 2 | +151.8% | 379.6% |
| PF_ZIGUSD | 2 | +36.8% | 46.6% |
| PF_RIVERUSD | 1 | +177.9% | 177.9% |
| PF_UNIUSD | 1 | -37.9% | 54.5% |

**Resolved since last scan:** PF_SOLUSD (crowded 2d, worst 861%)

_Persistence separates blips from durable structural payments - the raw evidence file for the funding-harvest hypothesis._

---
_All data from free public endpoints (Kraken, Coinbase, Gemini, CoinGecko). Nothing here is financial advice; flags are conditions to research, not trades to take._
