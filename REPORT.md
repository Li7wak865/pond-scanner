# Pond Scanner Report
**Scan time:** 2026-12-06 20:32 UTC

**Flags this scan:** 7 

## 1. Funding skew (crowded positioning)
| | Perp | Annualized funding | 24h vol |
|---|---|---|---|
| 🟢 | PF_SOLUSD | -329.3% | $768,087 |
| 🟢 | PF_RIVERUSD | -193.8% | $924,503 |
| 🟢 | PF_RAYUSD | -189.0% | $1,391,516 |
| 🟢 | PF_NEARUSD | +55.3% | $2,547,903 |
| ⚪ | PF_TRUMPUSD | +28.3% | $780,622 |
| ⚪ | PF_FILUSD | -12.2% | $1,448,448 |
| ⚪ | PF_ALGOUSD | -11.4% | $35,889,930 |
| ⚪ | PF_APTUSD | -7.7% | $1,641,690 |

_🟢 = crowd paying >30%/yr to hold a side. Historically mean-reverting; also a froth gauge. Rate math is approximate._

## 2. Cross-exchange basis (US venues)
- ⚪ **BTC** gap **0.073%** (kraken → gemini) — coinbase: $46,751.59, kraken: $46,745.90, gemini: $46,780.00
- ⚪ **ETH** gap **0.011%** (gemini → coinbase) — coinbase: $1,456.52, kraken: $1,456.45, gemini: $1,456.36

_Gaps under ~0.3% are normal noise/fees. Persistent large gaps usually mean withdrawal friction somewhere — information either way._

## 3. Small-coin radar (ranks ~250-500, whale-free zone)
| Coin | Rank | Mcap | 24h vol/mcap | 24h move |
|---|---|---|---|---|
| Power Protocol (POWER) | #443 | $37.4M | 1.96x | +182.7% |
| FIGHT (FIGHT) | #422 | $40.6M | 0.77x | -17.2% |

_⚠️ WATCHLIST ONLY. Volume spikes in small coins are often pumps, listings, or news. Research before touching; never a buy signal by itself._

## 4. Volatility regime (feeds your momentum bot)
- 🟢 **BTC: TRENDING** — efficiency ratio 0.54, realized vol 10d 113% vs 60d 60%
- 🟢 **ETH: TRENDING** — efficiency ratio 0.41, realized vol 10d 100% vs 60d 64%

_TRENDING = momentum strategies feed well. CHOPPY = expect your momentum bot to sit in cash a lot (correct behavior)._

## 5. Stablecoin pegs (mechanical stress gauge)
- 🟢 **FDUSD** $0.9949 (-0.51% vs peg)
- ⚪ **USDe** $0.9993 (-0.07% vs peg)
- ⚪ **USDT** $0.9993 (-0.07% vs peg)
- ⚪ **USDC** $0.9997 (-0.03% vs peg)
- ⚪ **DAI** $0.9999 (-0.01% vs peg)
- ⚪ **PYUSD** $1.0000 (+0.00% vs peg)

_Flags at ±0.3%. Small persistent discounts = redemption friction; large = panic. Tail risk on depegs is total loss - observation, not a trade._

## 6. Volatility spike (dislocation weather siren)
- ⚪ **BTC** 24h vol 94% vs 30d norm 77% (1.2x)
- ⚪ **ETH** 24h vol 81% vs 30d norm 85% (1.0x)

_>2x = markets dislocating; spreads widen and forced flows appear. Expect the momentum bot and basis gaps to behave unusually._

## 7. Funding persistence (days each perp has stayed crowded)
| Perp | Days crowded | Funding now | Worst seen |
|---|---|---|---|
| PF_RIVERUSD | 3 | -193.8% | 200.1% |
| PF_SOLUSD | 2 | -329.3% | 710.1% |
| PF_RAYUSD | 1 | -189.0% | 189.0% |
| PF_NEARUSD | 1 | +55.3% | 55.3% |

**Resolved since last scan:** PF_AVAXUSD (crowded 1d, worst 112%), PF_UNIUSD (crowded 3d, worst 96%), PF_FILUSD (crowded 1d, worst 36%), PF_TRUMPUSD (crowded 1d, worst 31%)

_Persistence separates blips from durable structural payments - the raw evidence file for the funding-harvest hypothesis._

---
_All data from free public endpoints (Kraken, Coinbase, Gemini, CoinGecko). Nothing here is financial advice; flags are conditions to research, not trades to take._
