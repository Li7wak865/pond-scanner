# Pond Scanner Report
**Scan time:** 2026-12-15 13:57 UTC

**Flags this scan:** 7 

## 1. Funding skew (crowded positioning)
| | Perp | Annualized funding | 24h vol |
|---|---|---|---|
| 🟢 | PF_SOLUSD | -457.2% | $838,081 |
| 🟢 | PF_CFGUSD | -201.4% | $2,386,740 |
| 🟢 | PF_ATOMUSD | +80.0% | $605,403 |
| 🟢 | PF_ICPUSD | -61.0% | $867,392 |
| 🟢 | PF_MOVRUSD | +46.9% | $646,026 |
| ⚪ | PF_UNIUSD | +27.7% | $794,111 |
| ⚪ | PF_RIVERUSD | +24.3% | $4,423,517 |
| ⚪ | PF_APTUSD | -18.9% | $1,063,781 |

_🟢 = crowd paying >30%/yr to hold a side. Historically mean-reverting; also a froth gauge. Rate math is approximate._

## 2. Cross-exchange basis (US venues)
- ⚪ **BTC** gap **0.015%** (gemini → coinbase) — coinbase: $45,823.54, kraken: $45,820.20, gemini: $45,816.63
- ⚪ **ETH** gap **0.099%** (gemini → kraken) — coinbase: $1,398.44, kraken: $1,398.53, gemini: $1,397.15

_Gaps under ~0.3% are normal noise/fees. Persistent large gaps usually mean withdrawal friction somewhere — information either way._

## 3. Small-coin radar (ranks ~250-500, whale-free zone)
| Coin | Rank | Mcap | 24h vol/mcap | 24h move |
|---|---|---|---|---|
| Initia (INIT) | #481 | $32.2M | 1.81x | -17.5% |

_⚠️ WATCHLIST ONLY. Volume spikes in small coins are often pumps, listings, or news. Research before touching; never a buy signal by itself._

## 4. Volatility regime (feeds your momentum bot)
- 🟢 **BTC: TRENDING** — efficiency ratio 0.44, realized vol 10d 79% vs 60d 64%
- 🟢 **ETH: TRENDING** — efficiency ratio 0.37, realized vol 10d 72% vs 60d 65%

_TRENDING = momentum strategies feed well. CHOPPY = expect your momentum bot to sit in cash a lot (correct behavior)._

## 5. Stablecoin pegs (mechanical stress gauge)
- 🟢 **FDUSD** $0.9953 (-0.47% vs peg)
- ⚪ **DAI** $1.0010 (+0.10% vs peg)
- ⚪ **USDT** $0.9993 (-0.07% vs peg)
- ⚪ **USDe** $0.9996 (-0.04% vs peg)
- ⚪ **USDC** $0.9996 (-0.04% vs peg)
- ⚪ **PYUSD** $1.0000 (+0.00% vs peg)

_Flags at ±0.3%. Small persistent discounts = redemption friction; large = panic. Tail risk on depegs is total loss - observation, not a trade._

## 6. Volatility spike (dislocation weather siren)
- ⚪ **BTC** 24h vol 80% vs 30d norm 80% (1.0x)
- ⚪ **ETH** 24h vol 84% vs 30d norm 84% (1.0x)

_>2x = markets dislocating; spreads widen and forced flows appear. Expect the momentum bot and basis gaps to behave unusually._

## 7. Funding persistence (days each perp has stayed crowded)
| Perp | Days crowded | Funding now | Worst seen |
|---|---|---|---|
| PF_MOVRUSD | 3 | +46.9% | 303.9% |
| PF_SOLUSD | 2 | -457.2% | 457.2% |
| PF_CFGUSD | 1 | -201.4% | 201.4% |
| PF_ATOMUSD | 1 | +80.0% | 80.0% |
| PF_ICPUSD | 1 | -61.0% | 61.0% |

**Resolved since last scan:** PF_RIVERUSD (crowded 3d, worst 116%), PF_NEARUSD (crowded 2d, worst 75%), PF_UNIUSD (crowded 3d, worst 136%)

_Persistence separates blips from durable structural payments - the raw evidence file for the funding-harvest hypothesis._

---
_All data from free public endpoints (Kraken, Coinbase, Gemini, CoinGecko). Nothing here is financial advice; flags are conditions to research, not trades to take._
