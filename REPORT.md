# Pond Scanner Report
**Scan time:** 2026-12-08 18:29 UTC

**Flags this scan:** 7 

## 1. Funding skew (crowded positioning)
| | Perp | Annualized funding | 24h vol |
|---|---|---|---|
| 🟢 | PF_RIVERUSD | -87.2% | $6,135,051 |
| 🟢 | PF_NEARUSD | -87.1% | $2,368,992 |
| 🟢 | PF_TRUMPUSD | -41.6% | $799,912 |
| ⚪ | PF_MOVRUSD | -22.5% | $533,026 |
| ⚪ | PF_DOTUSD | -12.8% | $3,397,729 |
| ⚪ | PF_APTUSD | -12.0% | $735,449 |
| ⚪ | PF_WLDUSD | -11.0% | $1,243,239 |
| ⚪ | PF_LDOUSD | -8.4% | $1,214,266 |

_🟢 = crowd paying >30%/yr to hold a side. Historically mean-reverting; also a froth gauge. Rate math is approximate._

## 2. Cross-exchange basis (US venues)
- ⚪ **BTC** gap **0.013%** (gemini → kraken) — coinbase: $47,428.87, kraken: $47,429.80, gemini: $47,423.77
- ⚪ **ETH** gap **0.039%** (gemini → kraken) — coinbase: $1,433.37, kraken: $1,433.40, gemini: $1,432.84

_Gaps under ~0.3% are normal noise/fees. Persistent large gaps usually mean withdrawal friction somewhere — information either way._

## 3. Small-coin radar (ranks ~250-500, whale-free zone)
| Coin | Rank | Mcap | 24h vol/mcap | 24h move |
|---|---|---|---|---|
| OpenEden (EDEN) | #465 | $35.4M | 2.81x | +124.2% |
| WINkLink (WIN) | #374 | $49.2M | 2.23x | +17.6% |
| Numeraire (NMR) | #348 | $54.3M | 0.85x | +19.0% |

_⚠️ WATCHLIST ONLY. Volume spikes in small coins are often pumps, listings, or news. Research before touching; never a buy signal by itself._

## 4. Volatility regime (feeds your momentum bot)
- 🟢 **BTC: TRENDING** — efficiency ratio 0.48, realized vol 10d 114% vs 60d 60%
- 🟢 **ETH: TRENDING** — efficiency ratio 0.41, realized vol 10d 94% vs 60d 62%

_TRENDING = momentum strategies feed well. CHOPPY = expect your momentum bot to sit in cash a lot (correct behavior)._

## 5. Stablecoin pegs (mechanical stress gauge)
- 🟢 **FDUSD** $0.9947 (-0.53% vs peg)
- ⚪ **USDT** $0.9994 (-0.06% vs peg)
- ⚪ **USDe** $0.9995 (-0.05% vs peg)
- ⚪ **USDC** $0.9997 (-0.03% vs peg)
- ⚪ **PYUSD** $1.0000 (-0.00% vs peg)
- ⚪ **DAI** $1.0000 (+0.00% vs peg)

_Flags at ±0.3%. Small persistent discounts = redemption friction; large = panic. Tail risk on depegs is total loss - observation, not a trade._

## 6. Volatility spike (dislocation weather siren)
- ⚪ **BTC** 24h vol 63% vs 30d norm 79% (0.8x)
- ⚪ **ETH** 24h vol 61% vs 30d norm 86% (0.7x)

_>2x = markets dislocating; spreads widen and forced flows appear. Expect the momentum bot and basis gaps to behave unusually._

## 7. Funding persistence (days each perp has stayed crowded)
| Perp | Days crowded | Funding now | Worst seen |
|---|---|---|---|
| PF_RIVERUSD | 5 | -87.2% | 200.1% |
| PF_NEARUSD | 3 | -87.1% | 102.8% |
| PF_TRUMPUSD | 1 | -41.6% | 41.6% |

**Resolved since last scan:** PF_SOLUSD (crowded 4d, worst 728%), PF_RAYUSD (crowded 3d, worst 189%)

_Persistence separates blips from durable structural payments - the raw evidence file for the funding-harvest hypothesis._

---
_All data from free public endpoints (Kraken, Coinbase, Gemini, CoinGecko). Nothing here is financial advice; flags are conditions to research, not trades to take._
