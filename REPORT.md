# Pond Scanner Report
**Scan time:** 2026-12-05 20:31 UTC

**Flags this scan:** 12 

## 1. Funding skew (crowded positioning)
| | Perp | Annualized funding | 24h vol |
|---|---|---|---|
| 🟢 | PF_SOLUSD | -495.8% | $1,822,314 |
| 🟢 | PF_RIVERUSD | -145.7% | $3,793,757 |
| 🟢 | PF_RUNEUSD | -137.0% | $614,083 |
| 🟢 | PF_RAYUSD | -125.8% | $739,726 |
| 🟢 | PF_LINKUSD | -122.5% | $787,148 |
| 🟢 | PF_UNIUSD | +68.7% | $1,058,756 |
| ⚪ | PF_ALICEUSD | -27.6% | $1,598,572 |
| ⚪ | PF_SPXUSD | -26.9% | $859,854 |

_🟢 = crowd paying >30%/yr to hold a side. Historically mean-reverting; also a froth gauge. Rate math is approximate._

## 2. Cross-exchange basis (US venues)
- ⚪ **BTC** gap **0.136%** (kraken → gemini) — coinbase: $43,199.16, kraken: $43,194.00, gemini: $43,252.83
- ⚪ **ETH** gap **0.125%** (kraken → gemini) — coinbase: $1,316.76, kraken: $1,316.60, gemini: $1,318.25

_Gaps under ~0.3% are normal noise/fees. Persistent large gaps usually mean withdrawal friction somewhere — information either way._

## 3. Small-coin radar (ranks ~250-500, whale-free zone)
| Coin | Rank | Mcap | 24h vol/mcap | 24h move |
|---|---|---|---|---|
| FIGHT (FIGHT) | #365 | $49.2M | 1.13x | +15.4% |
| ApeCoin (APE) | #460 | $34.3M | 0.76x | -19.3% |
| Fartcoin (FARTCOIN) | #344 | $53.3M | 0.57x | -21.9% |

_⚠️ WATCHLIST ONLY. Volume spikes in small coins are often pumps, listings, or news. Research before touching; never a buy signal by itself._

## 4. Volatility regime (feeds your momentum bot)
- 🟢 **BTC: TRENDING** — efficiency ratio 0.74, realized vol 10d 92% vs 60d 55%
- 🟢 **ETH: TRENDING** — efficiency ratio 0.66, realized vol 10d 74% vs 60d 60%

_TRENDING = momentum strategies feed well. CHOPPY = expect your momentum bot to sit in cash a lot (correct behavior)._

## 5. Stablecoin pegs (mechanical stress gauge)
- 🟢 **FDUSD** $0.9926 (-0.74% vs peg)
- ⚪ **USDe** $0.9989 (-0.11% vs peg)
- ⚪ **USDT** $0.9991 (-0.09% vs peg)
- ⚪ **USDC** $0.9996 (-0.04% vs peg)
- ⚪ **DAI** $1.0000 (+0.00% vs peg)
- ⚪ **PYUSD** $1.0000 (+0.00% vs peg)

_Flags at ±0.3%. Small persistent discounts = redemption friction; large = panic. Tail risk on depegs is total loss - observation, not a trade._

## 6. Volatility spike (dislocation weather siren)
- 🟢 **BTC** 24h vol 183% vs 30d norm 75% (2.5x)
- 🟢 **ETH** 24h vol 216% vs 30d norm 83% (2.6x)

_>2x = markets dislocating; spreads widen and forced flows appear. Expect the momentum bot and basis gaps to behave unusually._

## 7. Funding persistence (days each perp has stayed crowded)
| Perp | Days crowded | Funding now | Worst seen |
|---|---|---|---|
| PF_RAYUSD | 3 | -125.8% | 360.2% |
| PF_RIVERUSD | 2 | -145.7% | 200.1% |
| PF_UNIUSD | 2 | +68.7% | 95.8% |
| PF_SOLUSD | 1 | -495.8% | 495.8% |
| PF_RUNEUSD | 1 | -137.0% | 144.0% |
| PF_LINKUSD | 1 | -122.5% | 253.7% |

**Resolved since last scan:** PF_ICPUSD (crowded 2d, worst 149%), PF_NEARUSD (crowded 1d, worst 117%), PF_ATOMUSD (crowded 1d, worst 84%), PF_AVAXUSD (crowded 1d, worst 75%), PF_ZROUSD (crowded 1d, worst 38%), PF_SUIUSD (crowded 1d, worst 37%)

_Persistence separates blips from durable structural payments - the raw evidence file for the funding-harvest hypothesis._

---
_All data from free public endpoints (Kraken, Coinbase, Gemini, CoinGecko). Nothing here is financial advice; flags are conditions to research, not trades to take._
