# Pond Scanner Report
**Scan time:** 2026-12-12 09:36 UTC

**Flags this scan:** 4 

## 1. Funding skew (crowded positioning)
| | Perp | Annualized funding | 24h vol |
|---|---|---|---|
| 🟢 | PF_SOLUSD | +820.8% | $949,499 |
| 🟢 | PF_RIVERUSD | +136.3% | $10,349,841 |
| ⚪ | PF_APEUSD | -21.2% | $3,575,869 |
| ⚪ | PF_NEARUSD | -12.6% | $1,940,803 |
| ⚪ | PF_DOTUSD | -12.5% | $6,252,311 |
| ⚪ | PF_SUIUSD | -11.8% | $3,961,302 |
| ⚪ | PF_FETUSD | -8.9% | $10,318,403 |
| ⚪ | PF_PONSUSD | +8.7% | $5,046,140 |

_🟢 = crowd paying >30%/yr to hold a side. Historically mean-reverting; also a froth gauge. Rate math is approximate._

## 2. Cross-exchange basis (US venues)
- ⚪ **BTC** gap **0.057%** (gemini → coinbase) — coinbase: $47,661.18, kraken: $47,660.90, gemini: $47,634.00
- ⚪ **ETH** gap **0.018%** (gemini → coinbase) — coinbase: $1,462.88, kraken: $1,462.78, gemini: $1,462.61

_Gaps under ~0.3% are normal noise/fees. Persistent large gaps usually mean withdrawal friction somewhere — information either way._

## 3. Small-coin radar (ranks ~250-500, whale-free zone)
| Coin | Rank | Mcap | 24h vol/mcap | 24h move |
|---|---|---|---|---|
| Semicon Bull 3X ETF (bStocks Tokenized ETF) (SOXLB) | #379 | $49.5M | 2.05x | +16.5% |
| River (RIVER) | #392 | $47.3M | 0.55x | +53.1% |

_⚠️ WATCHLIST ONLY. Volume spikes in small coins are often pumps, listings, or news. Research before touching; never a buy signal by itself._

## 4. Volatility regime (feeds your momentum bot)
- 🟢 **BTC: TRENDING** — efficiency ratio 0.41, realized vol 10d 129% vs 60d 64%
- 🟡 **ETH: MIXED** — efficiency ratio 0.35, realized vol 10d 104% vs 60d 64%

_TRENDING = momentum strategies feed well. CHOPPY = expect your momentum bot to sit in cash a lot (correct behavior)._

## 5. Stablecoin pegs (mechanical stress gauge)
- ⚪ **FDUSD** $0.9986 (-0.14% vs peg)
- ⚪ **USDT** $0.9996 (-0.04% vs peg)
- ⚪ **USDC** $0.9998 (-0.02% vs peg)
- ⚪ **USDe** $0.9998 (-0.02% vs peg)
- ⚪ **DAI** $1.0000 (-0.00% vs peg)
- ⚪ **PYUSD** $1.0000 (-0.00% vs peg)

_Flags at ±0.3%. Small persistent discounts = redemption friction; large = panic. Tail risk on depegs is total loss - observation, not a trade._

## 6. Volatility spike (dislocation weather siren)
- ⚪ **BTC** 24h vol 61% vs 30d norm 82% (0.7x)
- ⚪ **ETH** 24h vol 59% vs 30d norm 87% (0.7x)

_>2x = markets dislocating; spreads widen and forced flows appear. Expect the momentum bot and basis gaps to behave unusually._

## 7. Funding persistence (days each perp has stayed crowded)
| Perp | Days crowded | Funding now | Worst seen |
|---|---|---|---|
| PF_SOLUSD | 3 | +820.8% | 820.8% |
| PF_RIVERUSD | 3 | +136.3% | 136.3% |

**Resolved since last scan:** PF_ICPUSD (crowded 2d, worst 89%), PF_NEARUSD (crowded 2d, worst 49%)

_Persistence separates blips from durable structural payments - the raw evidence file for the funding-harvest hypothesis._

---
_All data from free public endpoints (Kraken, Coinbase, Gemini, CoinGecko). Nothing here is financial advice; flags are conditions to research, not trades to take._
