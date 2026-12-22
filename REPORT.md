# Pond Scanner Report
**Scan time:** 2026-12-22 00:37 UTC

**Flags this scan:** 8 

## 1. Funding skew (crowded positioning)
| | Perp | Annualized funding | 24h vol |
|---|---|---|---|
| 🟢 | PF_MOVRUSD | +160.5% | $1,547,584 |
| 🟢 | PF_TRUMPUSD | -107.7% | $568,628 |
| 🟢 | PF_RIVERUSD | -91.7% | $3,106,861 |
| 🟢 | PF_UNIUSD | -35.2% | $515,212 |
| ⚪ | PF_NEARUSD | -28.5% | $1,859,321 |
| ⚪ | PF_CFGUSD | -26.9% | $3,786,740 |
| ⚪ | PF_ONDOUSD | -26.1% | $30,561,311 |
| ⚪ | PF_WLDUSD | -14.5% | $4,389,934 |

_🟢 = crowd paying >30%/yr to hold a side. Historically mean-reverting; also a froth gauge. Rate math is approximate._

## 2. Cross-exchange basis (US venues)
- ⚪ **BTC** gap **0.006%** (kraken → gemini) — coinbase: $44,931.05, kraken: $44,930.40, gemini: $44,933.26
- ⚪ **ETH** gap **0.077%** (kraken → gemini) — coinbase: $1,484.94, kraken: $1,484.90, gemini: $1,486.05

_Gaps under ~0.3% are normal noise/fees. Persistent large gaps usually mean withdrawal friction somewhere — information either way._

## 3. Small-coin radar (ranks ~250-500, whale-free zone)
| Coin | Rank | Mcap | 24h vol/mcap | 24h move |
|---|---|---|---|---|
| o1.exchange (O) | #341 | $56.3M | 1.36x | -21.3% |
| Initia (INIT) | #356 | $51.6M | 1.21x | -30.5% |
| SkyAI (SKYAI) | #381 | $46.5M | 0.76x | -58.5% |

_⚠️ WATCHLIST ONLY. Volume spikes in small coins are often pumps, listings, or news. Research before touching; never a buy signal by itself._

## 4. Volatility regime (feeds your momentum bot)
- 🟢 **BTC: TRENDING** — efficiency ratio 0.38, realized vol 10d 43% vs 60d 65%
- 🔴 **ETH: CHOPPY** — efficiency ratio 0.16, realized vol 10d 67% vs 60d 69%

_TRENDING = momentum strategies feed well. CHOPPY = expect your momentum bot to sit in cash a lot (correct behavior)._

## 5. Stablecoin pegs (mechanical stress gauge)
- 🟢 **FDUSD** $0.9969 (-0.31% vs peg)
- ⚪ **USDe** $0.9993 (-0.07% vs peg)
- ⚪ **USDT** $0.9993 (-0.07% vs peg)
- ⚪ **USDC** $0.9997 (-0.03% vs peg)
- ⚪ **DAI** $1.0000 (+0.00% vs peg)
- ⚪ **PYUSD** $1.0000 (+0.00% vs peg)

_Flags at ±0.3%. Small persistent discounts = redemption friction; large = panic. Tail risk on depegs is total loss - observation, not a trade._

## 6. Volatility spike (dislocation weather siren)
- ⚪ **BTC** 24h vol 42% vs 30d norm 78% (0.5x)
- ⚪ **ETH** 24h vol 61% vs 30d norm 82% (0.7x)

_>2x = markets dislocating; spreads widen and forced flows appear. Expect the momentum bot and basis gaps to behave unusually._

## 7. Funding persistence (days each perp has stayed crowded)
| Perp | Days crowded | Funding now | Worst seen |
|---|---|---|---|
| PF_MOVRUSD | 4 | +160.5% | 264.4% |
| PF_TRUMPUSD | 2 | -107.7% | 107.7% |
| PF_UNIUSD | 2 | -35.2% | 112.3% |
| PF_RIVERUSD | 1 | -91.7% | 91.7% |

**Resolved since last scan:** PF_SOLUSD (crowded 3d, worst 768%), PF_ZIGUSD (crowded 2d, worst 36%), PF_CFGUSD (crowded 2d, worst 31%)

_Persistence separates blips from durable structural payments - the raw evidence file for the funding-harvest hypothesis._

---
_All data from free public endpoints (Kraken, Coinbase, Gemini, CoinGecko). Nothing here is financial advice; flags are conditions to research, not trades to take._
