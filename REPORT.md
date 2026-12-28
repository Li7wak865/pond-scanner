# Pond Scanner Report
**Scan time:** 2026-12-28 22:29 UTC

**Flags this scan:** 5 

## 1. Funding skew (crowded positioning)
| | Perp | Annualized funding | 24h vol |
|---|---|---|---|
| 🟢 | PF_MOVRUSD | +308.6% | $1,104,462 |
| 🟢 | PF_RIVERUSD | +150.8% | $4,871,924 |
| ⚪ | PF_NEARUSD | +28.9% | $2,390,430 |
| ⚪ | PF_TRUMPUSD | -16.9% | $711,191 |
| ⚪ | PF_ZROUSD | +16.4% | $1,268,440 |
| ⚪ | PF_BATUSD | +14.0% | $4,006,728 |
| ⚪ | PF_DOTUSD | -9.9% | $8,443,084 |
| ⚪ | PF_SUIUSD | -8.7% | $3,796,315 |

_🟢 = crowd paying >30%/yr to hold a side. Historically mean-reverting; also a froth gauge. Rate math is approximate._

## 2. Cross-exchange basis (US venues)
- ⚪ **BTC** gap **0.025%** (coinbase → kraken) — coinbase: $48,554.42, kraken: $48,566.80, gemini: $48,566.00
- ⚪ **ETH** gap **0.022%** (coinbase → kraken) — coinbase: $1,554.14, kraken: $1,554.48, gemini: $1,554.41

_Gaps under ~0.3% are normal noise/fees. Persistent large gaps usually mean withdrawal friction somewhere — information either way._

## 3. Small-coin radar (ranks ~250-500, whale-free zone)
| Coin | Rank | Mcap | 24h vol/mcap | 24h move |
|---|---|---|---|---|
| HOME (HOME) | #311 | $64.1M | 4.59x | +57.2% |
| SkyAI (SKYAI) | #324 | $61.1M | 0.92x | -38.1% |

_⚠️ WATCHLIST ONLY. Volume spikes in small coins are often pumps, listings, or news. Research before touching; never a buy signal by itself._

## 4. Volatility regime (feeds your momentum bot)
- 🔴 **BTC: CHOPPY** — efficiency ratio 0.05, realized vol 10d 57% vs 60d 69%
- 🔴 **ETH: CHOPPY** — efficiency ratio 0.17, realized vol 10d 44% vs 60d 69%

_TRENDING = momentum strategies feed well. CHOPPY = expect your momentum bot to sit in cash a lot (correct behavior)._

## 5. Stablecoin pegs (mechanical stress gauge)
- 🟢 **FDUSD** $0.9956 (-0.44% vs peg)
- ⚪ **USDT** $0.9992 (-0.08% vs peg)
- ⚪ **USDe** $0.9995 (-0.05% vs peg)
- ⚪ **USDC** $0.9997 (-0.03% vs peg)
- ⚪ **DAI** $0.9999 (-0.01% vs peg)
- ⚪ **PYUSD** $1.0000 (-0.00% vs peg)

_Flags at ±0.3%. Small persistent discounts = redemption friction; large = panic. Tail risk on depegs is total loss - observation, not a trade._

## 6. Volatility spike (dislocation weather siren)
- ⚪ **BTC** 24h vol 35% vs 30d norm 77% (0.5x)
- ⚪ **ETH** 24h vol 39% vs 30d norm 80% (0.5x)

_>2x = markets dislocating; spreads widen and forced flows appear. Expect the momentum bot and basis gaps to behave unusually._

## 7. Funding persistence (days each perp has stayed crowded)
| Perp | Days crowded | Funding now | Worst seen |
|---|---|---|---|
| PF_MOVRUSD | 3 | +308.6% | 308.6% |
| PF_RIVERUSD | 2 | +150.8% | 162.6% |

**Resolved since last scan:** PF_NEARUSD (crowded 2d, worst 50%)

_Persistence separates blips from durable structural payments - the raw evidence file for the funding-harvest hypothesis._

---
_All data from free public endpoints (Kraken, Coinbase, Gemini, CoinGecko). Nothing here is financial advice; flags are conditions to research, not trades to take._
