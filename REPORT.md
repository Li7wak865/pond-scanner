# Pond Scanner Report
**Scan time:** 2026-12-08 02:01 UTC

**Flags this scan:** 6 

## 1. Funding skew (crowded positioning)
| | Perp | Annualized funding | 24h vol |
|---|---|---|---|
| 🟢 | PF_SOLUSD | +145.7% | $1,117,724 |
| 🟢 | PF_RAYUSD | -143.2% | $711,896 |
| 🟢 | PF_RIVERUSD | -117.2% | $2,219,406 |
| 🟢 | PF_NEARUSD | +102.8% | $3,005,400 |
| ⚪ | PF_ZROUSD | +22.8% | $587,434 |
| ⚪ | PF_TRUMPUSD | -16.8% | $1,713,556 |
| ⚪ | PF_DOTUSD | -14.3% | $2,169,041 |
| ⚪ | PF_WLDUSD | -9.8% | $1,769,098 |

_🟢 = crowd paying >30%/yr to hold a side. Historically mean-reverting; also a froth gauge. Rate math is approximate._

## 2. Cross-exchange basis (US venues)
- ⚪ **BTC** gap **0.082%** (coinbase → gemini) — coinbase: $46,897.36, kraken: $46,905.20, gemini: $46,936.00
- ⚪ **ETH** gap **0.064%** (coinbase → gemini) — coinbase: $1,429.28, kraken: $1,429.50, gemini: $1,430.20

_Gaps under ~0.3% are normal noise/fees. Persistent large gaps usually mean withdrawal friction somewhere — information either way._

## 3. Small-coin radar (ranks ~250-500, whale-free zone)
| Coin | Rank | Mcap | 24h vol/mcap | 24h move |
|---|---|---|---|---|
| FIGHT (FIGHT) | #385 | $47.1M | 0.66x | +15.5% |

_⚠️ WATCHLIST ONLY. Volume spikes in small coins are often pumps, listings, or news. Research before touching; never a buy signal by itself._

## 4. Volatility regime (feeds your momentum bot)
- 🟢 **BTC: TRENDING** — efficiency ratio 0.49, realized vol 10d 113% vs 60d 60%
- 🟢 **ETH: TRENDING** — efficiency ratio 0.41, realized vol 10d 93% vs 60d 62%

_TRENDING = momentum strategies feed well. CHOPPY = expect your momentum bot to sit in cash a lot (correct behavior)._

## 5. Stablecoin pegs (mechanical stress gauge)
- 🟢 **FDUSD** $0.9944 (-0.56% vs peg)
- ⚪ **USDe** $0.9993 (-0.07% vs peg)
- ⚪ **USDT** $0.9994 (-0.06% vs peg)
- ⚪ **USDC** $0.9997 (-0.03% vs peg)
- ⚪ **PYUSD** $0.9999 (-0.01% vs peg)
- ⚪ **DAI** $0.9999 (-0.01% vs peg)

_Flags at ±0.3%. Small persistent discounts = redemption friction; large = panic. Tail risk on depegs is total loss - observation, not a trade._

## 6. Volatility spike (dislocation weather siren)
- ⚪ **BTC** 24h vol 76% vs 30d norm 78% (1.0x)
- ⚪ **ETH** 24h vol 65% vs 30d norm 86% (0.8x)

_>2x = markets dislocating; spreads widen and forced flows appear. Expect the momentum bot and basis gaps to behave unusually._

## 7. Funding persistence (days each perp has stayed crowded)
| Perp | Days crowded | Funding now | Worst seen |
|---|---|---|---|
| PF_RIVERUSD | 5 | -117.2% | 200.1% |
| PF_SOLUSD | 4 | +145.7% | 727.7% |
| PF_RAYUSD | 3 | -143.2% | 189.0% |
| PF_NEARUSD | 3 | +102.8% | 102.8% |

**Resolved since last scan:** PF_STRKUSD (crowded 2d, worst 37%)

_Persistence separates blips from durable structural payments - the raw evidence file for the funding-harvest hypothesis._

---
_All data from free public endpoints (Kraken, Coinbase, Gemini, CoinGecko). Nothing here is financial advice; flags are conditions to research, not trades to take._
