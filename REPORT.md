# Pond Scanner Report
**Scan time:** 2026-12-22 23:08 UTC

**Flags this scan:** 6 

## 1. Funding skew (crowded positioning)
| | Perp | Annualized funding | 24h vol |
|---|---|---|---|
| 🟢 | PF_RIVERUSD | +303.7% | $3,103,735 |
| 🟢 | PF_NEARUSD | +132.4% | $5,144,990 |
| 🟢 | PF_RAYUSD | -69.2% | $597,065 |
| 🟢 | PF_XRPUSD | +35.3% | $20,563,833 |
| ⚪ | PF_WLDUSD | -29.4% | $8,192,650 |
| ⚪ | PF_SPXUSD | -28.2% | $538,837 |
| ⚪ | PF_DOTUSD | +22.6% | $2,874,700 |
| ⚪ | PF_TRXUSD | +21.2% | $925,450 |

_🟢 = crowd paying >30%/yr to hold a side. Historically mean-reverting; also a froth gauge. Rate math is approximate._

## 2. Cross-exchange basis (US venues)
- ⚪ **BTC** gap **0.032%** (coinbase → gemini) — coinbase: $48,618.69, kraken: $48,625.20, gemini: $48,634.13
- ⚪ **ETH** gap **0.079%** (coinbase → gemini) — coinbase: $1,564.06, kraken: $1,564.33, gemini: $1,565.30

_Gaps under ~0.3% are normal noise/fees. Persistent large gaps usually mean withdrawal friction somewhere — information either way._

## 3. Small-coin radar (ranks ~250-500, whale-free zone)
| Coin | Rank | Mcap | 24h vol/mcap | 24h move |
|---|---|---|---|---|
| o1.exchange (O) | #470 | $35.2M | 2.87x | -37.9% |
| Power Protocol (POWER) | #499 | $31.6M | 0.66x | +18.5% |

_⚠️ WATCHLIST ONLY. Volume spikes in small coins are often pumps, listings, or news. Research before touching; never a buy signal by itself._

## 4. Volatility regime (feeds your momentum bot)
- 🟡 **BTC: MIXED** — efficiency ratio 0.26, realized vol 10d 65% vs 60d 69%
- 🔴 **ETH: CHOPPY** — efficiency ratio 0.07, realized vol 10d 73% vs 60d 70%

_TRENDING = momentum strategies feed well. CHOPPY = expect your momentum bot to sit in cash a lot (correct behavior)._

## 5. Stablecoin pegs (mechanical stress gauge)
- ⚪ **FDUSD** $0.9979 (-0.21% vs peg)
- ⚪ **USDT** $0.9991 (-0.09% vs peg)
- ⚪ **USDe** $0.9991 (-0.09% vs peg)
- ⚪ **USDC** $0.9996 (-0.04% vs peg)
- ⚪ **PYUSD** $0.9999 (-0.01% vs peg)
- ⚪ **DAI** $1.0000 (+0.00% vs peg)

_Flags at ±0.3%. Small persistent discounts = redemption friction; large = panic. Tail risk on depegs is total loss - observation, not a trade._

## 6. Volatility spike (dislocation weather siren)
- ⚪ **BTC** 24h vol 97% vs 30d norm 80% (1.2x)
- ⚪ **ETH** 24h vol 93% vs 30d norm 83% (1.1x)

_>2x = markets dislocating; spreads widen and forced flows appear. Expect the momentum bot and basis gaps to behave unusually._

## 7. Funding persistence (days each perp has stayed crowded)
| Perp | Days crowded | Funding now | Worst seen |
|---|---|---|---|
| PF_RIVERUSD | 1 | +303.7% | 303.7% |
| PF_NEARUSD | 1 | +132.4% | 132.4% |
| PF_RAYUSD | 1 | -69.2% | 69.2% |
| PF_XRPUSD | 1 | +35.3% | 35.3% |

**Resolved since last scan:** PF_SOLUSD (crowded 1d, worst 365%), PF_MOVRUSD (crowded 4d, worst 264%), PF_UNIUSD (crowded 2d, worst 112%)

_Persistence separates blips from durable structural payments - the raw evidence file for the funding-harvest hypothesis._

---
_All data from free public endpoints (Kraken, Coinbase, Gemini, CoinGecko). Nothing here is financial advice; flags are conditions to research, not trades to take._
