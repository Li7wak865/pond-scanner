# Pond Scanner Report
**Scan time:** 2026-12-26 05:55 UTC

**Flags this scan:** 4 

## 1. Funding skew (crowded positioning)
| | Perp | Annualized funding | 24h vol |
|---|---|---|---|
| 🟢 | PF_SOLUSD | -787.0% | $1,062,806 |
| 🟢 | PF_RIVERUSD | +122.3% | $1,283,901 |
| ⚪ | PF_SUPERUSD | -17.3% | $3,910,509 |
| ⚪ | PF_ONDOUSD | -11.4% | $7,493,538 |
| ⚪ | PF_FILUSD | -11.1% | $3,405,267 |
| ⚪ | PF_NEARUSD | -9.4% | $1,419,595 |
| ⚪ | PF_CRVUSD | +6.9% | $2,835,321 |
| ⚪ | PF_JTOUSD | -6.0% | $1,045,148 |

_🟢 = crowd paying >30%/yr to hold a side. Historically mean-reverting; also a froth gauge. Rate math is approximate._

## 2. Cross-exchange basis (US venues)
- ⚪ **BTC** gap **0.015%** (kraken → coinbase) — coinbase: $48,943.34, kraken: $48,936.20, gemini: $48,942.56
- ⚪ **ETH** gap **0.029%** (gemini → coinbase) — coinbase: $1,559.48, kraken: $1,559.20, gemini: $1,559.03

_Gaps under ~0.3% are normal noise/fees. Persistent large gaps usually mean withdrawal friction somewhere — information either way._

## 3. Small-coin radar (ranks ~250-500, whale-free zone)
| Coin | Rank | Mcap | 24h vol/mcap | 24h move |
|---|---|---|---|---|
| Catizen (CATI) | #469 | $35.1M | 2.10x | +19.7% |
| ETHGas (GWEI) | #463 | $36.0M | 0.77x | +16.8% |

_⚠️ WATCHLIST ONLY. Volume spikes in small coins are often pumps, listings, or news. Research before touching; never a buy signal by itself._

## 4. Volatility regime (feeds your momentum bot)
- 🔴 **BTC: CHOPPY** — efficiency ratio 0.10, realized vol 10d 57% vs 60d 69%
- 🔴 **ETH: CHOPPY** — efficiency ratio 0.17, realized vol 10d 59% vs 60d 70%

_TRENDING = momentum strategies feed well. CHOPPY = expect your momentum bot to sit in cash a lot (correct behavior)._

## 5. Stablecoin pegs (mechanical stress gauge)
- ⚪ **FDUSD** $0.9979 (-0.21% vs peg)
- ⚪ **USDT** $0.9994 (-0.06% vs peg)
- ⚪ **USDe** $0.9996 (-0.04% vs peg)
- ⚪ **PYUSD** $0.9997 (-0.03% vs peg)
- ⚪ **USDC** $0.9997 (-0.03% vs peg)
- ⚪ **DAI** $0.9999 (-0.01% vs peg)

_Flags at ±0.3%. Small persistent discounts = redemption friction; large = panic. Tail risk on depegs is total loss - observation, not a trade._

## 6. Volatility spike (dislocation weather siren)
- ⚪ **BTC** 24h vol 43% vs 30d norm 78% (0.5x)
- ⚪ **ETH** 24h vol 51% vs 30d norm 81% (0.6x)

_>2x = markets dislocating; spreads widen and forced flows appear. Expect the momentum bot and basis gaps to behave unusually._

## 7. Funding persistence (days each perp has stayed crowded)
| Perp | Days crowded | Funding now | Worst seen |
|---|---|---|---|
| PF_SOLUSD | 3 | -787.0% | 804.6% |
| PF_RIVERUSD | 3 | +122.3% | 177.9% |

**Resolved since last scan:** PF_SUPERUSD (crowded 2d, worst 160%), PF_NEARUSD (crowded 2d, worst 32%)

_Persistence separates blips from durable structural payments - the raw evidence file for the funding-harvest hypothesis._

---
_All data from free public endpoints (Kraken, Coinbase, Gemini, CoinGecko). Nothing here is financial advice; flags are conditions to research, not trades to take._
