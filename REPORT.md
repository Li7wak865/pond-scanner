# Pond Scanner Report
**Scan time:** 2027-01-02 18:24 UTC

**Flags this scan:** 4 

## 1. Funding skew (crowded positioning)
| | Perp | Annualized funding | 24h vol |
|---|---|---|---|
| 🟢 | PF_SOLUSD | -422.2% | $680,907 |
| 🟢 | PF_RIVERUSD | +84.0% | $2,035,548 |
| 🟢 | PF_UNIUSD | +62.5% | $640,670 |
| ⚪ | PF_ICPUSD | -29.5% | $582,825 |
| ⚪ | PF_NEARUSD | -28.5% | $6,266,160 |
| ⚪ | PF_GRASSUSD | +24.0% | $1,800,164 |
| ⚪ | PF_SPXUSD | -20.5% | $729,706 |
| ⚪ | PF_DOTUSD | -18.4% | $14,308,693 |

_🟢 = crowd paying >30%/yr to hold a side. Historically mean-reverting; also a froth gauge. Rate math is approximate._

## 2. Cross-exchange basis (US venues)
- ⚪ **BTC** gap **0.017%** (kraken → gemini) — coinbase: $47,542.26, kraken: $47,537.90, gemini: $47,545.95
- ⚪ **ETH** gap **0.118%** (gemini → coinbase) — coinbase: $1,517.39, kraken: $1,517.35, gemini: $1,515.60

_Gaps under ~0.3% are normal noise/fees. Persistent large gaps usually mean withdrawal friction somewhere — information either way._

## 3. Small-coin radar (ranks ~250-500, whale-free zone)
Nothing unusual. ⚪

## 4. Volatility regime (feeds your momentum bot)
- 🔴 **BTC: CHOPPY** — efficiency ratio 0.00, realized vol 10d 48% vs 60d 70%
- 🔴 **ETH: CHOPPY** — efficiency ratio 0.07, realized vol 10d 39% vs 60d 70%

_TRENDING = momentum strategies feed well. CHOPPY = expect your momentum bot to sit in cash a lot (correct behavior)._

## 5. Stablecoin pegs (mechanical stress gauge)
- 🟢 **FDUSD** $0.9938 (-0.62% vs peg)
- ⚪ **USDT** $0.9994 (-0.06% vs peg)
- ⚪ **USDe** $0.9996 (-0.04% vs peg)
- ⚪ **USDC** $0.9998 (-0.02% vs peg)
- ⚪ **DAI** $1.0000 (+0.00% vs peg)
- ⚪ **PYUSD** $1.0000 (+0.00% vs peg)

_Flags at ±0.3%. Small persistent discounts = redemption friction; large = panic. Tail risk on depegs is total loss - observation, not a trade._

## 6. Volatility spike (dislocation weather siren)
- ⚪ **BTC** 24h vol 61% vs 30d norm 72% (0.8x)
- ⚪ **ETH** 24h vol 63% vs 30d norm 77% (0.8x)

_>2x = markets dislocating; spreads widen and forced flows appear. Expect the momentum bot and basis gaps to behave unusually._

## 7. Funding persistence (days each perp has stayed crowded)
| Perp | Days crowded | Funding now | Worst seen |
|---|---|---|---|
| PF_RIVERUSD | 7 | +84.0% | 250.4% |
| PF_SOLUSD | 1 | -422.2% | 422.2% |
| PF_UNIUSD | 1 | +62.5% | 62.5% |

**Resolved since last scan:** PF_NEARUSD (crowded 2d, worst 117%), PF_GRASSUSD (crowded 1d, worst 33%), PF_SPXUSD (crowded 1d, worst 33%)

_Persistence separates blips from durable structural payments - the raw evidence file for the funding-harvest hypothesis._

---
_All data from free public endpoints (Kraken, Coinbase, Gemini, CoinGecko). Nothing here is financial advice; flags are conditions to research, not trades to take._
