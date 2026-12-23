# Pond Scanner Report
**Scan time:** 2026-12-23 06:02 UTC

**Flags this scan:** 5 

## 1. Funding skew (crowded positioning)
| | Perp | Annualized funding | 24h vol |
|---|---|---|---|
| 🟢 | PF_SOLUSD | +401.0% | $1,281,954 |
| 🟢 | PF_MOVRUSD | +341.9% | $1,101,356 |
| 🟢 | PF_UNIUSD | -58.7% | $600,485 |
| 🟢 | PF_NEARUSD | +49.1% | $5,680,126 |
| ⚪ | PF_TRUMPUSD | -26.3% | $539,415 |
| ⚪ | PF_RIVERUSD | +21.1% | $3,487,222 |
| ⚪ | PF_ZROUSD | -16.5% | $655,317 |
| ⚪ | PF_WLDUSD | -16.3% | $7,941,235 |

_🟢 = crowd paying >30%/yr to hold a side. Historically mean-reverting; also a froth gauge. Rate math is approximate._

## 2. Cross-exchange basis (US venues)
- ⚪ **BTC** gap **0.028%** (kraken → gemini) — coinbase: $47,079.24, kraken: $47,074.30, gemini: $47,087.37
- ⚪ **ETH** gap **0.099%** (coinbase → gemini) — coinbase: $1,520.85, kraken: $1,521.59, gemini: $1,522.36

_Gaps under ~0.3% are normal noise/fees. Persistent large gaps usually mean withdrawal friction somewhere — information either way._

## 3. Small-coin radar (ranks ~250-500, whale-free zone)
| Coin | Rank | Mcap | 24h vol/mcap | 24h move |
|---|---|---|---|---|
| o1.exchange (O) | #484 | $32.9M | 3.71x | -32.3% |

_⚠️ WATCHLIST ONLY. Volume spikes in small coins are often pumps, listings, or news. Research before touching; never a buy signal by itself._

## 4. Volatility regime (feeds your momentum bot)
- 🔴 **BTC: CHOPPY** — efficiency ratio 0.17, realized vol 10d 60% vs 60d 68%
- 🔴 **ETH: CHOPPY** — efficiency ratio 0.09, realized vol 10d 71% vs 60d 70%

_TRENDING = momentum strategies feed well. CHOPPY = expect your momentum bot to sit in cash a lot (correct behavior)._

## 5. Stablecoin pegs (mechanical stress gauge)
- ⚪ **FDUSD** $0.9977 (-0.23% vs peg)
- ⚪ **USDT** $0.9990 (-0.10% vs peg)
- ⚪ **USDe** $0.9992 (-0.08% vs peg)
- ⚪ **USDC** $0.9995 (-0.05% vs peg)
- ⚪ **PYUSD** $1.0000 (-0.00% vs peg)
- ⚪ **DAI** $1.0000 (+0.00% vs peg)

_Flags at ±0.3%. Small persistent discounts = redemption friction; large = panic. Tail risk on depegs is total loss - observation, not a trade._

## 6. Volatility spike (dislocation weather siren)
- ⚪ **BTC** 24h vol 100% vs 30d norm 80% (1.3x)
- ⚪ **ETH** 24h vol 86% vs 30d norm 83% (1.0x)

_>2x = markets dislocating; spreads widen and forced flows appear. Expect the momentum bot and basis gaps to behave unusually._

## 7. Funding persistence (days each perp has stayed crowded)
| Perp | Days crowded | Funding now | Worst seen |
|---|---|---|---|
| PF_NEARUSD | 2 | +49.1% | 132.4% |
| PF_SOLUSD | 1 | +401.0% | 401.0% |
| PF_MOVRUSD | 1 | +341.9% | 341.9% |
| PF_UNIUSD | 1 | -58.7% | 58.7% |

**Resolved since last scan:** PF_RIVERUSD (crowded 2d, worst 304%), PF_RAYUSD (crowded 2d, worst 69%), PF_XRPUSD (crowded 2d, worst 35%)

_Persistence separates blips from durable structural payments - the raw evidence file for the funding-harvest hypothesis._

---
_All data from free public endpoints (Kraken, Coinbase, Gemini, CoinGecko). Nothing here is financial advice; flags are conditions to research, not trades to take._
