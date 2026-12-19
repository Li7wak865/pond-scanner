# Pond Scanner Report
**Scan time:** 2026-12-19 12:11 UTC

**Flags this scan:** 4 

## 1. Funding skew (crowded positioning)
| | Perp | Annualized funding | 24h vol |
|---|---|---|---|
| 🟢 | PF_SOLUSD | +330.8% | $1,039,572 |
| 🟢 | PF_RIVERUSD | -44.6% | $3,343,118 |
| ⚪ | PF_NEARUSD | +21.0% | $1,968,559 |
| ⚪ | PF_RAYUSD | -13.7% | $527,355 |
| ⚪ | PF_XRPUSD | +11.9% | $12,771,878 |
| ⚪ | PF_MNTUSD | +11.4% | $816,397 |
| ⚪ | PF_DOTUSD | -10.1% | $2,266,709 |
| ⚪ | PF_UNIUSD | +9.1% | $794,937 |

_🟢 = crowd paying >30%/yr to hold a side. Historically mean-reverting; also a froth gauge. Rate math is approximate._

## 2. Cross-exchange basis (US venues)
- ⚪ **BTC** gap **0.034%** (kraken → gemini) — coinbase: $47,129.26, kraken: $47,128.10, gemini: $47,144.00
- ⚪ **ETH** gap **0.024%** (coinbase → gemini) — coinbase: $1,562.88, kraken: $1,562.95, gemini: $1,563.25

_Gaps under ~0.3% are normal noise/fees. Persistent large gaps usually mean withdrawal friction somewhere — information either way._

## 3. Small-coin radar (ranks ~250-500, whale-free zone)
| Coin | Rank | Mcap | 24h vol/mcap | 24h move |
|---|---|---|---|---|
| Momentum (MMT) | #447 | $38.2M | 3.96x | +34.5% |
| Initia (INIT) | #292 | $72.9M | 1.09x | +31.7% |

_⚠️ WATCHLIST ONLY. Volume spikes in small coins are often pumps, listings, or news. Research before touching; never a buy signal by itself._

## 4. Volatility regime (feeds your momentum bot)
- 🟢 **BTC: TRENDING** — efficiency ratio 0.36, realized vol 10d 58% vs 60d 66%
- 🔴 **ETH: CHOPPY** — efficiency ratio 0.10, realized vol 10d 68% vs 60d 69%

_TRENDING = momentum strategies feed well. CHOPPY = expect your momentum bot to sit in cash a lot (correct behavior)._

## 5. Stablecoin pegs (mechanical stress gauge)
- ⚪ **FDUSD** $0.9981 (-0.19% vs peg)
- ⚪ **USDT** $0.9994 (-0.06% vs peg)
- ⚪ **USDe** $0.9996 (-0.04% vs peg)
- ⚪ **USDC** $0.9997 (-0.03% vs peg)
- ⚪ **DAI** $0.9999 (-0.01% vs peg)
- ⚪ **PYUSD** $1.0000 (+0.00% vs peg)

_Flags at ±0.3%. Small persistent discounts = redemption friction; large = panic. Tail risk on depegs is total loss - observation, not a trade._

## 6. Volatility spike (dislocation weather siren)
- ⚪ **BTC** 24h vol 58% vs 30d norm 82% (0.7x)
- ⚪ **ETH** 24h vol 85% vs 30d norm 86% (1.0x)

_>2x = markets dislocating; spreads widen and forced flows appear. Expect the momentum bot and basis gaps to behave unusually._

## 7. Funding persistence (days each perp has stayed crowded)
| Perp | Days crowded | Funding now | Worst seen |
|---|---|---|---|
| PF_RIVERUSD | 2 | -44.6% | 75.1% |
| PF_SOLUSD | 1 | +330.8% | 330.8% |

**Resolved since last scan:** PF_MOVRUSD (crowded 3d, worst 603%), PF_UNIUSD (crowded 1d, worst 81%)

_Persistence separates blips from durable structural payments - the raw evidence file for the funding-harvest hypothesis._

---
_All data from free public endpoints (Kraken, Coinbase, Gemini, CoinGecko). Nothing here is financial advice; flags are conditions to research, not trades to take._
