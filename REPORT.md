# Pond Scanner Report
**Scan time:** 2026-12-02 02:34 UTC

**Flags this scan:** 8 

## 1. Funding skew (crowded positioning)
| | Perp | Annualized funding | 24h vol |
|---|---|---|---|
| 🟢 | PF_RIVERUSD | -358.5% | $2,675,103 |
| 🟢 | PF_SOLUSD | +291.5% | $584,036 |
| 🟢 | PF_TRUMPUSD | -215.6% | $9,637,256 |
| 🟢 | PF_UNIUSD | +83.3% | $591,296 |
| 🟢 | PF_RUNEUSD | -48.3% | $806,045 |
| ⚪ | PF_APTUSD | +21.1% | $1,202,194 |
| ⚪ | PF_DOTUSD | -10.7% | $3,155,610 |
| ⚪ | PF_XRPUSD | -10.6% | $6,797,644 |

_🟢 = crowd paying >30%/yr to hold a side. Historically mean-reverting; also a froth gauge. Rate math is approximate._

## 2. Cross-exchange basis (US venues)
- ⚪ **BTC** gap **0.039%** (coinbase → gemini) — coinbase: $59,699.03, kraken: $59,719.40, gemini: $59,722.29
- ⚪ **ETH** gap **0.002%** (kraken → coinbase) — coinbase: $1,659.75, kraken: $1,659.71, gemini: $1,659.73

_Gaps under ~0.3% are normal noise/fees. Persistent large gaps usually mean withdrawal friction somewhere — information either way._

## 3. Small-coin radar (ranks ~250-500, whale-free zone)
| Coin | Rank | Mcap | 24h vol/mcap | 24h move |
|---|---|---|---|---|
| FIGHT (FIGHT) | #367 | $54.6M | 3.19x | +43.0% |
| Aria.AI (ARIA) | #472 | $38.3M | 0.86x | -30.1% |

_⚠️ WATCHLIST ONLY. Volume spikes in small coins are often pumps, listings, or news. Research before touching; never a buy signal by itself._

## 4. Volatility regime (feeds your momentum bot)
- 🟢 **BTC: TRENDING** — efficiency ratio 0.53, realized vol 10d 19% vs 60d 38%
- 🟢 **ETH: TRENDING** — efficiency ratio 0.47, realized vol 10d 16% vs 60d 51%

_TRENDING = momentum strategies feed well. CHOPPY = expect your momentum bot to sit in cash a lot (correct behavior)._

## 5. Stablecoin pegs (mechanical stress gauge)
- 🟢 **FDUSD** $0.9947 (-0.53% vs peg)
- ⚪ **USDT** $0.9991 (-0.09% vs peg)
- ⚪ **USDe** $0.9995 (-0.05% vs peg)
- ⚪ **USDC** $0.9996 (-0.04% vs peg)
- ⚪ **PYUSD** $0.9999 (-0.01% vs peg)
- ⚪ **DAI** $1.0000 (+0.00% vs peg)

_Flags at ±0.3%. Small persistent discounts = redemption friction; large = panic. Tail risk on depegs is total loss - observation, not a trade._

## 6. Volatility spike (dislocation weather siren)
- ⚪ **BTC** 24h vol 38% vs 30d norm 58% (0.7x)
- ⚪ **ETH** 24h vol 41% vs 30d norm 70% (0.6x)

_>2x = markets dislocating; spreads widen and forced flows appear. Expect the momentum bot and basis gaps to behave unusually._

## 7. Funding persistence (days each perp has stayed crowded)
| Perp | Days crowded | Funding now | Worst seen |
|---|---|---|---|
| PF_TRUMPUSD | 5 | -215.6% | 215.6% |
| PF_RIVERUSD | 1 | -358.5% | 358.5% |
| PF_SOLUSD | 1 | +291.5% | 291.5% |
| PF_UNIUSD | 1 | +83.3% | 83.3% |
| PF_RUNEUSD | 1 | -48.3% | 48.3% |

**Resolved since last scan:** PF_NEARUSD (crowded 2d, worst 67%)

_Persistence separates blips from durable structural payments - the raw evidence file for the funding-harvest hypothesis._

---
_All data from free public endpoints (Kraken, Coinbase, Gemini, CoinGecko). Nothing here is financial advice; flags are conditions to research, not trades to take._
