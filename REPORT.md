# Pond Scanner Report
**Scan time:** 2026-12-17 22:06 UTC

**Flags this scan:** 8 

## 1. Funding skew (crowded positioning)
| | Perp | Annualized funding | 24h vol |
|---|---|---|---|
| 🟢 | PF_MOVRUSD | -262.4% | $1,741,063 |
| 🟢 | PF_NEARUSD | +81.2% | $2,279,241 |
| 🟢 | PF_SOLUSD | -54.8% | $782,061 |
| 🟢 | PF_TRUMPUSD | -42.4% | $1,552,034 |
| ⚪ | PF_ZROUSD | +25.5% | $932,145 |
| ⚪ | PF_RIVERUSD | -17.0% | $6,305,256 |
| ⚪ | PF_TIAUSD | +16.4% | $1,583,787 |
| ⚪ | PF_CRVUSD | +14.5% | $7,008,532 |

_🟢 = crowd paying >30%/yr to hold a side. Historically mean-reverting; also a froth gauge. Rate math is approximate._

## 2. Cross-exchange basis (US venues)
- ⚪ **BTC** gap **0.015%** (gemini → coinbase) — coinbase: $45,769.18, kraken: $45,766.70, gemini: $45,762.13
- ⚪ **ETH** gap **0.137%** (kraken → gemini) — coinbase: $1,487.24, kraken: $1,486.83, gemini: $1,488.87

_Gaps under ~0.3% are normal noise/fees. Persistent large gaps usually mean withdrawal friction somewhere — information either way._

## 3. Small-coin radar (ranks ~250-500, whale-free zone)
| Coin | Rank | Mcap | 24h vol/mcap | 24h move |
|---|---|---|---|---|
| Notcoin (NOT) | #484 | $33.1M | 3.46x | +50.8% |
| Initia (INIT) | #361 | $52.0M | 1.51x | +33.2% |
| Semicon Bull 3X ETF (bStocks Tokenized ETF) (SOXLB) | #349 | $55.9M | 1.34x | +16.4% |
| MultiversX (EGLD) | #286 | $73.6M | 0.51x | +30.8% |

_⚠️ WATCHLIST ONLY. Volume spikes in small coins are often pumps, listings, or news. Research before touching; never a buy signal by itself._

## 4. Volatility regime (feeds your momentum bot)
- 🟢 **BTC: TRENDING** — efficiency ratio 0.40, realized vol 10d 71% vs 60d 66%
- 🔴 **ETH: CHOPPY** — efficiency ratio 0.19, realized vol 10d 80% vs 60d 69%

_TRENDING = momentum strategies feed well. CHOPPY = expect your momentum bot to sit in cash a lot (correct behavior)._

## 5. Stablecoin pegs (mechanical stress gauge)
- ⚪ **FDUSD** $0.9975 (-0.25% vs peg)
- ⚪ **USDT** $0.9990 (-0.10% vs peg)
- ⚪ **USDe** $0.9993 (-0.07% vs peg)
- ⚪ **USDC** $0.9995 (-0.05% vs peg)
- ⚪ **PYUSD** $0.9997 (-0.03% vs peg)
- ⚪ **DAI** $1.0000 (-0.00% vs peg)

_Flags at ±0.3%. Small persistent discounts = redemption friction; large = panic. Tail risk on depegs is total loss - observation, not a trade._

## 6. Volatility spike (dislocation weather siren)
- ⚪ **BTC** 24h vol 60% vs 30d norm 81% (0.7x)
- ⚪ **ETH** 24h vol 59% vs 30d norm 84% (0.7x)

_>2x = markets dislocating; spreads widen and forced flows appear. Expect the momentum bot and basis gaps to behave unusually._

## 7. Funding persistence (days each perp has stayed crowded)
| Perp | Days crowded | Funding now | Worst seen |
|---|---|---|---|
| PF_NEARUSD | 2 | +81.2% | 81.2% |
| PF_MOVRUSD | 1 | -262.4% | 500.9% |
| PF_SOLUSD | 1 | -54.8% | 820.8% |
| PF_TRUMPUSD | 1 | -42.4% | 42.4% |

**Resolved since last scan:** PF_ICPUSD (crowded 1d, worst 44%)

_Persistence separates blips from durable structural payments - the raw evidence file for the funding-harvest hypothesis._

---
_All data from free public endpoints (Kraken, Coinbase, Gemini, CoinGecko). Nothing here is financial advice; flags are conditions to research, not trades to take._
