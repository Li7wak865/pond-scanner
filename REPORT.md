# Pond Scanner Report
**Scan time:** 2026-12-21 05:42 UTC

**Flags this scan:** 4 

## 1. Funding skew (crowded positioning)
| | Perp | Annualized funding | 24h vol |
|---|---|---|---|
| 🟢 | PF_SOLUSD | +768.4% | $760,512 |
| 🟢 | PF_MOVRUSD | +122.4% | $1,171,729 |
| 🟢 | PF_RIVERUSD | +50.9% | $1,797,893 |
| ⚪ | PF_NEARUSD | +20.9% | $1,797,524 |
| ⚪ | PF_ONDOUSD | -12.5% | $14,858,285 |
| ⚪ | PF_EIGENUSD | +9.8% | $2,261,174 |
| ⚪ | PF_WLDUSD | -8.7% | $5,182,556 |
| ⚪ | PF_ZROUSD | -7.7% | $526,635 |

_🟢 = crowd paying >30%/yr to hold a side. Historically mean-reverting; also a froth gauge. Rate math is approximate._

## 2. Cross-exchange basis (US venues)
- ⚪ **BTC** gap **0.022%** (coinbase → gemini) — coinbase: $45,576.77, kraken: $45,579.70, gemini: $45,586.58
- ⚪ **ETH** gap **0.086%** (kraken → gemini) — coinbase: $1,506.91, kraken: $1,506.89, gemini: $1,508.18

_Gaps under ~0.3% are normal noise/fees. Persistent large gaps usually mean withdrawal friction somewhere — information either way._

## 3. Small-coin radar (ranks ~250-500, whale-free zone)
| Coin | Rank | Mcap | 24h vol/mcap | 24h move |
|---|---|---|---|---|
| o1.exchange (O) | #297 | $70.1M | 0.70x | -17.6% |

_⚠️ WATCHLIST ONLY. Volume spikes in small coins are often pumps, listings, or news. Research before touching; never a buy signal by itself._

## 4. Volatility regime (feeds your momentum bot)
- 🟢 **BTC: TRENDING** — efficiency ratio 0.38, realized vol 10d 42% vs 60d 65%
- 🔴 **ETH: CHOPPY** — efficiency ratio 0.15, realized vol 10d 65% vs 60d 68%

_TRENDING = momentum strategies feed well. CHOPPY = expect your momentum bot to sit in cash a lot (correct behavior)._

## 5. Stablecoin pegs (mechanical stress gauge)
- ⚪ **FDUSD** $0.9982 (-0.18% vs peg)
- ⚪ **USDT** $0.9995 (-0.05% vs peg)
- ⚪ **USDe** $0.9997 (-0.03% vs peg)
- ⚪ **USDC** $0.9997 (-0.03% vs peg)
- ⚪ **DAI** $1.0000 (+0.00% vs peg)
- ⚪ **PYUSD** $1.0000 (+0.00% vs peg)

_Flags at ±0.3%. Small persistent discounts = redemption friction; large = panic. Tail risk on depegs is total loss - observation, not a trade._

## 6. Volatility spike (dislocation weather siren)
- ⚪ **BTC** 24h vol 62% vs 30d norm 80% (0.8x)
- ⚪ **ETH** 24h vol 71% vs 30d norm 84% (0.8x)

_>2x = markets dislocating; spreads widen and forced flows appear. Expect the momentum bot and basis gaps to behave unusually._

## 7. Funding persistence (days each perp has stayed crowded)
| Perp | Days crowded | Funding now | Worst seen |
|---|---|---|---|
| PF_MOVRUSD | 3 | +122.4% | 264.4% |
| PF_SOLUSD | 2 | +768.4% | 768.4% |
| PF_RIVERUSD | 1 | +50.9% | 50.9% |

**Resolved since last scan:** PF_ONDOUSD (crowded 2d, worst 32%)

_Persistence separates blips from durable structural payments - the raw evidence file for the funding-harvest hypothesis._

---
_All data from free public endpoints (Kraken, Coinbase, Gemini, CoinGecko). Nothing here is financial advice; flags are conditions to research, not trades to take._
