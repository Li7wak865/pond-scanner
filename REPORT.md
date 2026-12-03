# Pond Scanner Report
**Scan time:** 2026-12-03 07:24 UTC

**Flags this scan:** 12 

## 1. Funding skew (crowded positioning)
| | Perp | Annualized funding | 24h vol |
|---|---|---|---|
| 🟢 | PF_SOLUSD | -726.1% | $833,513 |
| 🟢 | PF_RIVERUSD | -164.9% | $2,839,058 |
| 🟢 | PF_TRUMPUSD | -76.4% | $2,171,389 |
| 🟢 | PF_RAYUSD | -53.7% | $726,779 |
| 🟢 | PF_NEARUSD | +48.9% | $4,094,499 |
| ⚪ | PF_ZROUSD | -17.8% | $649,080 |
| ⚪ | PF_ETHFIUSD | +17.5% | $1,101,216 |
| ⚪ | PF_APTUSD | +15.0% | $1,086,194 |

_🟢 = crowd paying >30%/yr to hold a side. Historically mean-reverting; also a froth gauge. Rate math is approximate._

## 2. Cross-exchange basis (US venues)
- ⚪ **BTC** gap **0.046%** (coinbase → kraken) — coinbase: $56,198.80, kraken: $56,224.50, gemini: $56,203.99
- ⚪ **ETH** gap **0.120%** (gemini → kraken) — coinbase: $1,579.23, kraken: $1,579.38, gemini: $1,577.49

_Gaps under ~0.3% are normal noise/fees. Persistent large gaps usually mean withdrawal friction somewhere — information either way._

## 3. Small-coin radar (ranks ~250-500, whale-free zone)
| Coin | Rank | Mcap | 24h vol/mcap | 24h move |
|---|---|---|---|---|
| Memecoin (MEME) | #485 | $35.8M | 4.34x | +87.1% |
| ApeCoin (APE) | #370 | $53.3M | 1.57x | -25.0% |
| MarsCoin (MARSCOIN) | #440 | $41.3M | 0.88x | +19.0% |
| River (RIVER) | #437 | $41.6M | 0.75x | +41.8% |
| EVAA Protocol (EVAA) | #277 | $79.7M | 0.67x | -29.2% |
| STONK (STONK) | #413 | $45.9M | 0.60x | +33.7% |

_⚠️ WATCHLIST ONLY. Volume spikes in small coins are often pumps, listings, or news. Research before touching; never a buy signal by itself._

## 4. Volatility regime (feeds your momentum bot)
- 🟢 **BTC: TRENDING** — efficiency ratio 0.54, realized vol 10d 30% vs 60d 38%
- 🟢 **ETH: TRENDING** — efficiency ratio 0.46, realized vol 10d 26% vs 60d 51%

_TRENDING = momentum strategies feed well. CHOPPY = expect your momentum bot to sit in cash a lot (correct behavior)._

## 5. Stablecoin pegs (mechanical stress gauge)
- 🟢 **FDUSD** $0.9943 (-0.57% vs peg)
- ⚪ **USDT** $0.9986 (-0.14% vs peg)
- ⚪ **USDe** $0.9988 (-0.12% vs peg)
- ⚪ **DAI** $0.9990 (-0.10% vs peg)
- ⚪ **USDC** $0.9992 (-0.08% vs peg)
- ⚪ **PYUSD** $0.9998 (-0.02% vs peg)

_Flags at ±0.3%. Small persistent discounts = redemption friction; large = panic. Tail risk on depegs is total loss - observation, not a trade._

## 6. Volatility spike (dislocation weather siren)
- ⚪ **BTC** 24h vol 73% vs 30d norm 60% (1.2x)
- ⚪ **ETH** 24h vol 88% vs 30d norm 72% (1.2x)

_>2x = markets dislocating; spreads widen and forced flows appear. Expect the momentum bot and basis gaps to behave unusually._

## 7. Funding persistence (days each perp has stayed crowded)
| Perp | Days crowded | Funding now | Worst seen |
|---|---|---|---|
| PF_TRUMPUSD | 6 | -76.4% | 215.6% |
| PF_SOLUSD | 2 | -726.1% | 726.1% |
| PF_RIVERUSD | 2 | -164.9% | 358.5% |
| PF_RAYUSD | 1 | -53.7% | 53.7% |
| PF_NEARUSD | 1 | +48.9% | 48.9% |

**Resolved since last scan:** PF_UNIUSD (crowded 2d, worst 83%), PF_RUNEUSD (crowded 2d, worst 48%)

_Persistence separates blips from durable structural payments - the raw evidence file for the funding-harvest hypothesis._

---
_All data from free public endpoints (Kraken, Coinbase, Gemini, CoinGecko). Nothing here is financial advice; flags are conditions to research, not trades to take._
