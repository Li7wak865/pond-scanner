# Pond Scanner Report
**Scan time:** 2026-12-13 04:28 UTC

**Flags this scan:** 1 

## 1. Funding skew (crowded positioning)
| | Perp | Annualized funding | 24h vol |
|---|---|---|---|
| ⚪ | PF_APTUSD | -22.4% | $1,418,316 |
| ⚪ | PF_NEARUSD | +14.9% | $2,057,837 |
| ⚪ | PF_VIRTUALUSD | -13.2% | $504,714 |
| ⚪ | PF_APEUSD | -10.8% | $1,472,520 |
| ⚪ | PF_FILUSD | +9.6% | $957,460 |
| ⚪ | PF_CFXUSD | -9.1% | $565,068 |
| ⚪ | PF_FARTCOINUSD | -8.3% | $7,081,853 |
| ⚪ | PF_ONDOUSD | -7.9% | $2,336,187 |

_🟢 = crowd paying >30%/yr to hold a side. Historically mean-reverting; also a froth gauge. Rate math is approximate._

## 2. Cross-exchange basis (US venues)
- ⚪ **BTC** gap **0.012%** (kraken → coinbase) — coinbase: $47,926.63, kraken: $47,920.70, gemini: $47,921.42
- ⚪ **ETH** gap **0.014%** (coinbase → gemini) — coinbase: $1,471.12, kraken: $1,471.17, gemini: $1,471.33

_Gaps under ~0.3% are normal noise/fees. Persistent large gaps usually mean withdrawal friction somewhere — information either way._

## 3. Small-coin radar (ranks ~250-500, whale-free zone)
| Coin | Rank | Mcap | 24h vol/mcap | 24h move |
|---|---|---|---|---|
| Power Protocol (POWER) | #502 | $32.0M | 0.71x | +66.3% |

_⚠️ WATCHLIST ONLY. Volume spikes in small coins are often pumps, listings, or news. Research before touching; never a buy signal by itself._

## 4. Volatility regime (feeds your momentum bot)
- 🟢 **BTC: TRENDING** — efficiency ratio 0.40, realized vol 10d 117% vs 60d 64%
- 🟡 **ETH: MIXED** — efficiency ratio 0.32, realized vol 10d 104% vs 60d 64%

_TRENDING = momentum strategies feed well. CHOPPY = expect your momentum bot to sit in cash a lot (correct behavior)._

## 5. Stablecoin pegs (mechanical stress gauge)
- ⚪ **FDUSD** $0.9977 (-0.23% vs peg)
- ⚪ **USDT** $0.9997 (-0.03% vs peg)
- ⚪ **USDe** $0.9997 (-0.03% vs peg)
- ⚪ **DAI** $0.9998 (-0.02% vs peg)
- ⚪ **USDC** $0.9998 (-0.02% vs peg)
- ⚪ **PYUSD** $1.0000 (+0.00% vs peg)

_Flags at ±0.3%. Small persistent discounts = redemption friction; large = panic. Tail risk on depegs is total loss - observation, not a trade._

## 6. Volatility spike (dislocation weather siren)
- ⚪ **BTC** 24h vol 26% vs 30d norm 81% (0.3x)
- ⚪ **ETH** 24h vol 24% vs 30d norm 86% (0.3x)

_>2x = markets dislocating; spreads widen and forced flows appear. Expect the momentum bot and basis gaps to behave unusually._

## 7. Funding persistence (days each perp has stayed crowded)
No perps currently crowded. ⚪

**Resolved since last scan:** PF_SOLUSD (crowded 4d, worst 821%), PF_RIVERUSD (crowded 4d, worst 136%)

_Persistence separates blips from durable structural payments - the raw evidence file for the funding-harvest hypothesis._

---
_All data from free public endpoints (Kraken, Coinbase, Gemini, CoinGecko). Nothing here is financial advice; flags are conditions to research, not trades to take._
