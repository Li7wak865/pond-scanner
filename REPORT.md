# Pond Scanner Report
**Scan time:** 2026-12-27 22:17 UTC

**Flags this scan:** 7 

## 1. Funding skew (crowded positioning)
| | Perp | Annualized funding | 24h vol |
|---|---|---|---|
| 🟢 | PF_SOLUSD | +309.9% | $907,227 |
| 🟢 | PF_MOVRUSD | -116.4% | $2,921,494 |
| 🟢 | PF_NEARUSD | +47.5% | $1,570,832 |
| 🟢 | PF_UNIUSD | -45.8% | $628,609 |
| 🟢 | PF_RIVERUSD | +38.5% | $2,048,768 |
| ⚪ | PF_XRPUSD | -17.6% | $7,184,635 |
| ⚪ | PF_CFGUSD | -17.3% | $1,443,540 |
| ⚪ | PF_CROUSD | -12.0% | $1,019,630 |

_🟢 = crowd paying >30%/yr to hold a side. Historically mean-reverting; also a froth gauge. Rate math is approximate._

## 2. Cross-exchange basis (US venues)
- ⚪ **BTC** gap **0.006%** (coinbase → gemini) — coinbase: $49,875.70, kraken: $49,877.20, gemini: $49,878.78
- ⚪ **ETH** gap **0.021%** (gemini → kraken) — coinbase: $1,593.64, kraken: $1,593.80, gemini: $1,593.47

_Gaps under ~0.3% are normal noise/fees. Persistent large gaps usually mean withdrawal friction somewhere — information either way._

## 3. Small-coin radar (ranks ~250-500, whale-free zone)
| Coin | Rank | Mcap | 24h vol/mcap | 24h move |
|---|---|---|---|---|
| HOME (HOME) | #424 | $40.6M | 1.31x | +20.0% |

_⚠️ WATCHLIST ONLY. Volume spikes in small coins are often pumps, listings, or news. Research before touching; never a buy signal by itself._

## 4. Volatility regime (feeds your momentum bot)
- 🔴 **BTC: CHOPPY** — efficiency ratio 0.10, realized vol 10d 56% vs 60d 69%
- 🟡 **ETH: MIXED** — efficiency ratio 0.20, realized vol 10d 51% vs 60d 70%

_TRENDING = momentum strategies feed well. CHOPPY = expect your momentum bot to sit in cash a lot (correct behavior)._

## 5. Stablecoin pegs (mechanical stress gauge)
- 🟢 **FDUSD** $0.9968 (-0.32% vs peg)
- ⚪ **USDT** $0.9995 (-0.05% vs peg)
- ⚪ **USDC** $0.9997 (-0.03% vs peg)
- ⚪ **USDe** $0.9997 (-0.03% vs peg)
- ⚪ **DAI** $1.0000 (+0.00% vs peg)
- ⚪ **PYUSD** $1.0000 (+0.00% vs peg)

_Flags at ±0.3%. Small persistent discounts = redemption friction; large = panic. Tail risk on depegs is total loss - observation, not a trade._

## 6. Volatility spike (dislocation weather siren)
- ⚪ **BTC** 24h vol 32% vs 30d norm 77% (0.4x)
- ⚪ **ETH** 24h vol 39% vs 30d norm 80% (0.5x)

_>2x = markets dislocating; spreads widen and forced flows appear. Expect the momentum bot and basis gaps to behave unusually._

## 7. Funding persistence (days each perp has stayed crowded)
| Perp | Days crowded | Funding now | Worst seen |
|---|---|---|---|
| PF_MOVRUSD | 2 | -116.4% | 292.7% |
| PF_SOLUSD | 1 | +309.9% | 748.5% |
| PF_NEARUSD | 1 | +47.5% | 49.8% |
| PF_UNIUSD | 1 | -45.8% | 45.8% |
| PF_RIVERUSD | 1 | +38.5% | 38.5% |

_Persistence separates blips from durable structural payments - the raw evidence file for the funding-harvest hypothesis._

---
_All data from free public endpoints (Kraken, Coinbase, Gemini, CoinGecko). Nothing here is financial advice; flags are conditions to research, not trades to take._
