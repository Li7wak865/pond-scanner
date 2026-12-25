# Pond Scanner Report
**Scan time:** 2026-12-25 06:02 UTC

**Flags this scan:** 6 

## 1. Funding skew (crowded positioning)
| | Perp | Annualized funding | 24h vol |
|---|---|---|---|
| 🟢 | PF_SOLUSD | +438.7% | $731,807 |
| 🟢 | PF_RAYUSD | -152.6% | $518,815 |
| 🟢 | PF_NEARUSD | +151.9% | $2,087,226 |
| 🟢 | PF_RIVERUSD | +138.1% | $1,870,970 |
| 🟢 | PF_MOVRUSD | +113.7% | $794,694 |
| ⚪ | PF_VIRTUALUSD | +15.2% | $1,735,667 |
| ⚪ | PF_UNIUSD | -14.4% | $683,973 |
| ⚪ | PF_WLDUSD | -10.9% | $6,072,861 |

_🟢 = crowd paying >30%/yr to hold a side. Historically mean-reverting; also a froth gauge. Rate math is approximate._

## 2. Cross-exchange basis (US venues)
- ⚪ **BTC** gap **0.040%** (gemini → kraken) — coinbase: $49,760.59, kraken: $49,768.50, gemini: $49,748.80
- ⚪ **ETH** gap **0.051%** (kraken → gemini) — coinbase: $1,575.21, kraken: $1,575.10, gemini: $1,575.91

_Gaps under ~0.3% are normal noise/fees. Persistent large gaps usually mean withdrawal friction somewhere — information either way._

## 3. Small-coin radar (ranks ~250-500, whale-free zone)
| Coin | Rank | Mcap | 24h vol/mcap | 24h move |
|---|---|---|---|---|
| SkyAI (SKYAI) | #277 | $76.1M | 0.70x | -18.7% |

_⚠️ WATCHLIST ONLY. Volume spikes in small coins are often pumps, listings, or news. Research before touching; never a buy signal by itself._

## 4. Volatility regime (feeds your momentum bot)
- 🟡 **BTC: MIXED** — efficiency ratio 0.25, realized vol 10d 55% vs 60d 69%
- 🟡 **ETH: MIXED** — efficiency ratio 0.30, realized vol 10d 59% vs 60d 70%

_TRENDING = momentum strategies feed well. CHOPPY = expect your momentum bot to sit in cash a lot (correct behavior)._

## 5. Stablecoin pegs (mechanical stress gauge)
- ⚪ **FDUSD** $0.9974 (-0.26% vs peg)
- ⚪ **USDT** $0.9995 (-0.05% vs peg)
- ⚪ **USDC** $0.9998 (-0.02% vs peg)
- ⚪ **USDe** $0.9998 (-0.02% vs peg)
- ⚪ **PYUSD** $0.9999 (-0.01% vs peg)
- ⚪ **DAI** $0.9999 (-0.01% vs peg)

_Flags at ±0.3%. Small persistent discounts = redemption friction; large = panic. Tail risk on depegs is total loss - observation, not a trade._

## 6. Volatility spike (dislocation weather siren)
- ⚪ **BTC** 24h vol 54% vs 30d norm 78% (0.7x)
- ⚪ **ETH** 24h vol 53% vs 30d norm 81% (0.7x)

_>2x = markets dislocating; spreads widen and forced flows appear. Expect the momentum bot and basis gaps to behave unusually._

## 7. Funding persistence (days each perp has stayed crowded)
| Perp | Days crowded | Funding now | Worst seen |
|---|---|---|---|
| PF_NEARUSD | 4 | +151.9% | 151.9% |
| PF_MOVRUSD | 3 | +113.7% | 379.6% |
| PF_SOLUSD | 2 | +438.7% | 438.7% |
| PF_RAYUSD | 2 | -152.6% | 186.2% |
| PF_RIVERUSD | 2 | +138.1% | 177.9% |

**Resolved since last scan:** PF_CROUSD (crowded 2d, worst 58%)

_Persistence separates blips from durable structural payments - the raw evidence file for the funding-harvest hypothesis._

---
_All data from free public endpoints (Kraken, Coinbase, Gemini, CoinGecko). Nothing here is financial advice; flags are conditions to research, not trades to take._
