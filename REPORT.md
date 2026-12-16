# Pond Scanner Report
**Scan time:** 2026-12-16 08:35 UTC

**Flags this scan:** 11 

## 1. Funding skew (crowded positioning)
| | Perp | Annualized funding | 24h vol |
|---|---|---|---|
| 🟢 | PF_SOLUSD | +384.9% | $814,305 |
| 🟢 | PF_ICPUSD | +94.2% | $1,046,047 |
| 🟢 | PF_CFGUSD | -52.5% | $2,719,630 |
| 🟢 | PF_RIVERUSD | -38.0% | $4,466,546 |
| 🟢 | PF_TRUMPUSD | -37.1% | $1,673,939 |
| 🟢 | PF_IMXUSD | -37.1% | $918,825 |
| 🟢 | PF_NEARUSD | +34.1% | $3,721,336 |
| ⚪ | PF_APTUSD | +12.8% | $2,745,992 |

_🟢 = crowd paying >30%/yr to hold a side. Historically mean-reverting; also a froth gauge. Rate math is approximate._

## 2. Cross-exchange basis (US venues)
- ⚪ **BTC** gap **0.019%** (gemini → coinbase) — coinbase: $44,466.11, kraken: $44,462.40, gemini: $44,457.85
- ⚪ **ETH** gap **0.050%** (kraken → gemini) — coinbase: $1,385.10, kraken: $1,385.06, gemini: $1,385.75

_Gaps under ~0.3% are normal noise/fees. Persistent large gaps usually mean withdrawal friction somewhere — information either way._

## 3. Small-coin radar (ranks ~250-500, whale-free zone)
| Coin | Rank | Mcap | 24h vol/mcap | 24h move |
|---|---|---|---|---|
| VeThor (VTHO) | #424 | $39.6M | 0.76x | +20.7% |
| Frax (prev. FXS) (FRAX) | #449 | $36.5M | 0.62x | +95.2% |
| Power Protocol (POWER) | #470 | $33.7M | 0.54x | +42.6% |

_⚠️ WATCHLIST ONLY. Volume spikes in small coins are often pumps, listings, or news. Research before touching; never a buy signal by itself._

## 4. Volatility regime (feeds your momentum bot)
- 🟢 **BTC: TRENDING** — efficiency ratio 0.47, realized vol 10d 68% vs 60d 65%
- 🟢 **ETH: TRENDING** — efficiency ratio 0.39, realized vol 10d 56% vs 60d 65%

_TRENDING = momentum strategies feed well. CHOPPY = expect your momentum bot to sit in cash a lot (correct behavior)._

## 5. Stablecoin pegs (mechanical stress gauge)
- 🟢 **FDUSD** $0.9958 (-0.42% vs peg)
- ⚪ **USDT** $0.9990 (-0.10% vs peg)
- ⚪ **USDe** $0.9992 (-0.08% vs peg)
- ⚪ **USDC** $0.9995 (-0.05% vs peg)
- ⚪ **DAI** $1.0000 (+0.00% vs peg)
- ⚪ **PYUSD** $1.0000 (+0.00% vs peg)

_Flags at ±0.3%. Small persistent discounts = redemption friction; large = panic. Tail risk on depegs is total loss - observation, not a trade._

## 6. Volatility spike (dislocation weather siren)
- ⚪ **BTC** 24h vol 64% vs 30d norm 81% (0.8x)
- ⚪ **ETH** 24h vol 57% vs 30d norm 84% (0.7x)

_>2x = markets dislocating; spreads widen and forced flows appear. Expect the momentum bot and basis gaps to behave unusually._

## 7. Funding persistence (days each perp has stayed crowded)
| Perp | Days crowded | Funding now | Worst seen |
|---|---|---|---|
| PF_SOLUSD | 3 | +384.9% | 457.2% |
| PF_ICPUSD | 2 | +94.2% | 94.2% |
| PF_CFGUSD | 2 | -52.5% | 201.4% |
| PF_RIVERUSD | 1 | -38.0% | 38.0% |
| PF_TRUMPUSD | 1 | -37.1% | 37.1% |
| PF_IMXUSD | 1 | -37.1% | 37.1% |
| PF_NEARUSD | 1 | +34.1% | 34.1% |

**Resolved since last scan:** PF_ATOMUSD (crowded 2d, worst 80%), PF_MOVRUSD (crowded 4d, worst 304%)

_Persistence separates blips from durable structural payments - the raw evidence file for the funding-harvest hypothesis._

---
_All data from free public endpoints (Kraken, Coinbase, Gemini, CoinGecko). Nothing here is financial advice; flags are conditions to research, not trades to take._
