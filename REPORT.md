# Pond Scanner Report
**Scan time:** 2026-12-04 20:51 UTC

**Flags this scan:** 7 

## 1. Funding skew (crowded positioning)
| | Perp | Annualized funding | 24h vol |
|---|---|---|---|
| 🟢 | PF_ICPUSD | -140.8% | $661,477 |
| 🟢 | PF_UNIUSD | -95.8% | $661,472 |
| 🟢 | PF_RAYUSD | +78.5% | $581,899 |
| 🟢 | PF_RIVERUSD | -63.2% | $4,445,731 |
| ⚪ | PF_TRUMPUSD | -24.6% | $1,033,598 |
| ⚪ | PF_FILUSD | +23.9% | $1,869,685 |
| ⚪ | PF_NEARUSD | +21.7% | $3,769,062 |
| ⚪ | PF_DOTUSD | -21.6% | $3,040,172 |

_🟢 = crowd paying >30%/yr to hold a side. Historically mean-reverting; also a froth gauge. Rate math is approximate._

## 2. Cross-exchange basis (US venues)
- ⚪ **BTC** gap **0.046%** (coinbase → gemini) — coinbase: $48,309.85, kraken: $48,329.90, gemini: $48,332.06
- ⚪ **ETH** gap **0.023%** (coinbase → gemini) — coinbase: $1,533.21, kraken: $1,533.47, gemini: $1,533.56

_Gaps under ~0.3% are normal noise/fees. Persistent large gaps usually mean withdrawal friction somewhere — information either way._

## 3. Small-coin radar (ranks ~250-500, whale-free zone)
| Coin | Rank | Mcap | 24h vol/mcap | 24h move |
|---|---|---|---|---|
| ApeCoin (APE) | #413 | $42.5M | 0.70x | -22.4% |
| WINkLink (WIN) | #457 | $36.4M | 0.55x | -19.2% |

_⚠️ WATCHLIST ONLY. Volume spikes in small coins are often pumps, listings, or news. Research before touching; never a buy signal by itself._

## 4. Volatility regime (feeds your momentum bot)
- 🟢 **BTC: TRENDING** — efficiency ratio 0.60, realized vol 10d 72% vs 60d 48%
- 🟢 **ETH: TRENDING** — efficiency ratio 0.37, realized vol 10d 30% vs 60d 52%

_TRENDING = momentum strategies feed well. CHOPPY = expect your momentum bot to sit in cash a lot (correct behavior)._

## 5. Stablecoin pegs (mechanical stress gauge)
- 🟢 **FDUSD** $0.9930 (-0.70% vs peg)
- ⚪ **USDT** $0.9986 (-0.14% vs peg)
- ⚪ **USDe** $0.9987 (-0.13% vs peg)
- ⚪ **USDC** $0.9991 (-0.09% vs peg)
- ⚪ **DAI** $1.0000 (+0.00% vs peg)
- ⚪ **PYUSD** $1.0000 (+0.00% vs peg)

_Flags at ±0.3%. Small persistent discounts = redemption friction; large = panic. Tail risk on depegs is total loss - observation, not a trade._

## 6. Volatility spike (dislocation weather siren)
- ⚪ **BTC** 24h vol 99% vs 30d norm 68% (1.5x)
- ⚪ **ETH** 24h vol 68% vs 30d norm 75% (0.9x)

_>2x = markets dislocating; spreads widen and forced flows appear. Expect the momentum bot and basis gaps to behave unusually._

## 7. Funding persistence (days each perp has stayed crowded)
| Perp | Days crowded | Funding now | Worst seen |
|---|---|---|---|
| PF_RAYUSD | 2 | +78.5% | 78.5% |
| PF_ICPUSD | 1 | -140.8% | 140.8% |
| PF_UNIUSD | 1 | -95.8% | 95.8% |
| PF_RIVERUSD | 1 | -63.2% | 63.2% |

**Resolved since last scan:** PF_HYPEUSD (crowded 1d, worst 846%), PF_RENDERUSD (crowded 1d, worst 65%), PF_APEUSD (crowded 1d, worst 37%), PF_AVAXUSD (crowded 1d, worst 33%)

_Persistence separates blips from durable structural payments - the raw evidence file for the funding-harvest hypothesis._

---
_All data from free public endpoints (Kraken, Coinbase, Gemini, CoinGecko). Nothing here is financial advice; flags are conditions to research, not trades to take._
