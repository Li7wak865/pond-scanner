# Pond Scanner Report
**Scan time:** 2026-12-29 07:10 UTC

**Flags this scan:** 7 

## 1. Funding skew (crowded positioning)
| | Perp | Annualized funding | 24h vol |
|---|---|---|---|
| 🟢 | PF_RIVERUSD | +103.5% | $4,615,744 |
| 🟢 | PF_NEARUSD | +87.9% | $2,737,812 |
| 🟢 | PF_MOVRUSD | +57.2% | $643,095 |
| 🟢 | PF_RENDERUSD | +35.5% | $601,804 |
| ⚪ | PF_UNIUSD | +14.0% | $805,102 |
| ⚪ | PF_ZROUSD | +12.5% | $771,854 |
| ⚪ | PF_VIRTUALUSD | +10.8% | $652,941 |
| ⚪ | PF_TRXUSD | +6.5% | $955,103 |

_🟢 = crowd paying >30%/yr to hold a side. Historically mean-reverting; also a froth gauge. Rate math is approximate._

## 2. Cross-exchange basis (US venues)
- ⚪ **BTC** gap **0.041%** (gemini → kraken) — coinbase: $48,842.18, kraken: $48,843.90, gemini: $48,824.00
- ⚪ **ETH** gap **0.112%** (gemini → coinbase) — coinbase: $1,569.56, kraken: $1,569.52, gemini: $1,567.81

_Gaps under ~0.3% are normal noise/fees. Persistent large gaps usually mean withdrawal friction somewhere — information either way._

## 3. Small-coin radar (ranks ~250-500, whale-free zone)
| Coin | Rank | Mcap | 24h vol/mcap | 24h move |
|---|---|---|---|---|
| HOME (HOME) | #338 | $58.0M | 3.88x | +37.1% |
| SkyAI (SKYAI) | #399 | $43.6M | 1.36x | -47.8% |

_⚠️ WATCHLIST ONLY. Volume spikes in small coins are often pumps, listings, or news. Research before touching; never a buy signal by itself._

## 4. Volatility regime (feeds your momentum bot)
- 🔴 **BTC: CHOPPY** — efficiency ratio 0.08, realized vol 10d 55% vs 60d 69%
- 🔴 **ETH: CHOPPY** — efficiency ratio 0.09, realized vol 10d 39% vs 60d 69%

_TRENDING = momentum strategies feed well. CHOPPY = expect your momentum bot to sit in cash a lot (correct behavior)._

## 5. Stablecoin pegs (mechanical stress gauge)
- 🟢 **FDUSD** $0.9959 (-0.41% vs peg)
- ⚪ **USDT** $0.9992 (-0.08% vs peg)
- ⚪ **USDe** $0.9994 (-0.06% vs peg)
- ⚪ **USDC** $0.9997 (-0.03% vs peg)
- ⚪ **DAI** $1.0000 (+0.00% vs peg)
- ⚪ **PYUSD** $1.0000 (+0.00% vs peg)

_Flags at ±0.3%. Small persistent discounts = redemption friction; large = panic. Tail risk on depegs is total loss - observation, not a trade._

## 6. Volatility spike (dislocation weather siren)
- ⚪ **BTC** 24h vol 26% vs 30d norm 77% (0.3x)
- ⚪ **ETH** 24h vol 32% vs 30d norm 80% (0.4x)

_>2x = markets dislocating; spreads widen and forced flows appear. Expect the momentum bot and basis gaps to behave unusually._

## 7. Funding persistence (days each perp has stayed crowded)
| Perp | Days crowded | Funding now | Worst seen |
|---|---|---|---|
| PF_MOVRUSD | 4 | +57.2% | 308.6% |
| PF_RIVERUSD | 3 | +103.5% | 162.6% |
| PF_NEARUSD | 1 | +87.9% | 87.9% |
| PF_RENDERUSD | 1 | +35.5% | 35.5% |

_Persistence separates blips from durable structural payments - the raw evidence file for the funding-harvest hypothesis._

---
_All data from free public endpoints (Kraken, Coinbase, Gemini, CoinGecko). Nothing here is financial advice; flags are conditions to research, not trades to take._
