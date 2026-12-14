# Pond Scanner Report
**Scan time:** 2026-12-14 14:08 UTC

**Flags this scan:** 7 

## 1. Funding skew (crowded positioning)
| | Perp | Annualized funding | 24h vol |
|---|---|---|---|
| 🟢 | PF_MOVRUSD | +303.9% | $508,151 |
| 🟢 | PF_SOLUSD | +145.8% | $835,684 |
| 🟢 | PF_RIVERUSD | +116.4% | $6,977,429 |
| 🟢 | PF_NEARUSD | +74.8% | $1,520,983 |
| 🟢 | PF_UNIUSD | +40.4% | $500,178 |
| ⚪ | PF_TRUMPUSD | -22.6% | $3,388,744 |
| ⚪ | PF_KAIAUSD | -15.8% | $1,879,568 |
| ⚪ | PF_TRXUSD | -11.8% | $847,932 |

_🟢 = crowd paying >30%/yr to hold a side. Historically mean-reverting; also a froth gauge. Rate math is approximate._

## 2. Cross-exchange basis (US venues)
- ⚪ **BTC** gap **0.024%** (coinbase → kraken) — coinbase: $46,909.10, kraken: $46,920.50, gemini: $46,914.21
- ⚪ **ETH** gap **0.021%** (coinbase → kraken) — coinbase: $1,453.79, kraken: $1,454.09, gemini: $1,454.00

_Gaps under ~0.3% are normal noise/fees. Persistent large gaps usually mean withdrawal friction somewhere — information either way._

## 3. Small-coin radar (ranks ~250-500, whale-free zone)
| Coin | Rank | Mcap | 24h vol/mcap | 24h move |
|---|---|---|---|---|
| OpenEden (EDEN) | #319 | $61.6M | 1.93x | +30.9% |

_⚠️ WATCHLIST ONLY. Volume spikes in small coins are often pumps, listings, or news. Research before touching; never a buy signal by itself._

## 4. Volatility regime (feeds your momentum bot)
- 🟢 **BTC: TRENDING** — efficiency ratio 0.40, realized vol 10d 83% vs 60d 64%
- 🟡 **ETH: MIXED** — efficiency ratio 0.31, realized vol 10d 73% vs 60d 64%

_TRENDING = momentum strategies feed well. CHOPPY = expect your momentum bot to sit in cash a lot (correct behavior)._

## 5. Stablecoin pegs (mechanical stress gauge)
- 🟢 **FDUSD** $0.9968 (-0.32% vs peg)
- ⚪ **USDT** $0.9995 (-0.05% vs peg)
- ⚪ **USDC** $0.9997 (-0.03% vs peg)
- ⚪ **USDe** $0.9998 (-0.02% vs peg)
- ⚪ **PYUSD** $0.9999 (-0.01% vs peg)
- ⚪ **DAI** $1.0000 (+0.00% vs peg)

_Flags at ±0.3%. Small persistent discounts = redemption friction; large = panic. Tail risk on depegs is total loss - observation, not a trade._

## 6. Volatility spike (dislocation weather siren)
- ⚪ **BTC** 24h vol 42% vs 30d norm 81% (0.5x)
- ⚪ **ETH** 24h vol 53% vs 30d norm 86% (0.6x)

_>2x = markets dislocating; spreads widen and forced flows appear. Expect the momentum bot and basis gaps to behave unusually._

## 7. Funding persistence (days each perp has stayed crowded)
| Perp | Days crowded | Funding now | Worst seen |
|---|---|---|---|
| PF_MOVRUSD | 2 | +303.9% | 303.9% |
| PF_RIVERUSD | 2 | +116.4% | 116.4% |
| PF_UNIUSD | 2 | +40.4% | 135.8% |
| PF_SOLUSD | 1 | +145.8% | 145.8% |
| PF_NEARUSD | 1 | +74.8% | 74.8% |

**Resolved since last scan:** PF_ETCUSD (crowded 2d, worst 54%)

_Persistence separates blips from durable structural payments - the raw evidence file for the funding-harvest hypothesis._

---
_All data from free public endpoints (Kraken, Coinbase, Gemini, CoinGecko). Nothing here is financial advice; flags are conditions to research, not trades to take._
