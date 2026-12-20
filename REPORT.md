# Pond Scanner Report
**Scan time:** 2026-12-20 05:03 UTC

**Flags this scan:** 5 

## 1. Funding skew (crowded positioning)
| | Perp | Annualized funding | 24h vol |
|---|---|---|---|
| 🟢 | PF_MOVRUSD | +173.1% | $733,580 |
| 🟢 | PF_UNIUSD | +98.8% | $561,515 |
| 🟢 | PF_RIVERUSD | -88.5% | $2,132,360 |
| 🟢 | PF_TRUMPUSD | -30.6% | $709,680 |
| ⚪ | PF_SUIUSD | +11.5% | $4,977,423 |
| ⚪ | PF_LDOUSD | +11.3% | $2,463,789 |
| ⚪ | PF_DOTUSD | +10.5% | $1,446,876 |
| ⚪ | PF_TIAUSD | +9.0% | $1,418,981 |

_🟢 = crowd paying >30%/yr to hold a side. Historically mean-reverting; also a froth gauge. Rate math is approximate._

## 2. Cross-exchange basis (US venues)
- ⚪ **BTC** gap **0.035%** (coinbase → gemini) — coinbase: $46,314.80, kraken: $46,315.50, gemini: $46,331.23
- ⚪ **ETH** gap **0.012%** (kraken → gemini) — coinbase: $1,542.76, kraken: $1,542.59, gemini: $1,542.78

_Gaps under ~0.3% are normal noise/fees. Persistent large gaps usually mean withdrawal friction somewhere — information either way._

## 3. Small-coin radar (ranks ~250-500, whale-free zone)
| Coin | Rank | Mcap | 24h vol/mcap | 24h move |
|---|---|---|---|---|
| o1.exchange (O) | #253 | $86.5M | 0.69x | -19.9% |

_⚠️ WATCHLIST ONLY. Volume spikes in small coins are often pumps, listings, or news. Research before touching; never a buy signal by itself._

## 4. Volatility regime (feeds your momentum bot)
- 🟢 **BTC: TRENDING** — efficiency ratio 0.37, realized vol 10d 41% vs 60d 65%
- 🔴 **ETH: CHOPPY** — efficiency ratio 0.13, realized vol 10d 62% vs 60d 69%

_TRENDING = momentum strategies feed well. CHOPPY = expect your momentum bot to sit in cash a lot (correct behavior)._

## 5. Stablecoin pegs (mechanical stress gauge)
- ⚪ **FDUSD** $0.9978 (-0.22% vs peg)
- ⚪ **USDT** $0.9994 (-0.06% vs peg)
- ⚪ **USDe** $0.9996 (-0.04% vs peg)
- ⚪ **USDC** $0.9997 (-0.03% vs peg)
- ⚪ **DAI** $0.9998 (-0.02% vs peg)
- ⚪ **PYUSD** $1.0000 (+0.00% vs peg)

_Flags at ±0.3%. Small persistent discounts = redemption friction; large = panic. Tail risk on depegs is total loss - observation, not a trade._

## 6. Volatility spike (dislocation weather siren)
- ⚪ **BTC** 24h vol 27% vs 30d norm 82% (0.3x)
- ⚪ **ETH** 24h vol 37% vs 30d norm 86% (0.4x)

_>2x = markets dislocating; spreads widen and forced flows appear. Expect the momentum bot and basis gaps to behave unusually._

## 7. Funding persistence (days each perp has stayed crowded)
| Perp | Days crowded | Funding now | Worst seen |
|---|---|---|---|
| PF_MOVRUSD | 2 | +173.1% | 258.9% |
| PF_RIVERUSD | 2 | -88.5% | 88.5% |
| PF_UNIUSD | 1 | +98.8% | 98.8% |
| PF_TRUMPUSD | 1 | -30.6% | 30.6% |

**Resolved since last scan:** PF_NEARUSD (crowded 2d, worst 31%), PF_ZROUSD (crowded 2d, worst 31%)

_Persistence separates blips from durable structural payments - the raw evidence file for the funding-harvest hypothesis._

---
_All data from free public endpoints (Kraken, Coinbase, Gemini, CoinGecko). Nothing here is financial advice; flags are conditions to research, not trades to take._
