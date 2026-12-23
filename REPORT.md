# Pond Scanner Report
**Scan time:** 2026-12-23 22:58 UTC

**Flags this scan:** 4 

## 1. Funding skew (crowded positioning)
| | Perp | Annualized funding | 24h vol |
|---|---|---|---|
| 🟢 | PF_MOVRUSD | +379.6% | $1,597,104 |
| 🟢 | PF_SOLUSD | -255.7% | $857,864 |
| 🟢 | PF_ZIGUSD | -46.6% | $926,761 |
| 🟢 | PF_NEARUSD | +45.1% | $2,508,471 |
| ⚪ | PF_SUIUSD | +21.8% | $9,225,607 |
| ⚪ | PF_UNIUSD | +15.9% | $521,231 |
| ⚪ | PF_RIVERUSD | -14.0% | $3,226,489 |
| ⚪ | PF_BATUSD | -10.5% | $720,149 |

_🟢 = crowd paying >30%/yr to hold a side. Historically mean-reverting; also a froth gauge. Rate math is approximate._

## 2. Cross-exchange basis (US venues)
- ⚪ **BTC** gap **0.048%** (gemini → kraken) — coinbase: $46,967.50, kraken: $46,973.20, gemini: $46,950.78
- ⚪ **ETH** gap **0.059%** (coinbase → gemini) — coinbase: $1,516.21, kraken: $1,516.26, gemini: $1,517.10

_Gaps under ~0.3% are normal noise/fees. Persistent large gaps usually mean withdrawal friction somewhere — information either way._

## 3. Small-coin radar (ranks ~250-500, whale-free zone)
Nothing unusual. ⚪

## 4. Volatility regime (feeds your momentum bot)
- 🔴 **BTC: CHOPPY** — efficiency ratio 0.17, realized vol 10d 61% vs 60d 68%
- 🔴 **ETH: CHOPPY** — efficiency ratio 0.09, realized vol 10d 72% vs 60d 70%

_TRENDING = momentum strategies feed well. CHOPPY = expect your momentum bot to sit in cash a lot (correct behavior)._

## 5. Stablecoin pegs (mechanical stress gauge)
- ⚪ **FDUSD** $0.9974 (-0.26% vs peg)
- ⚪ **USDT** $0.9991 (-0.09% vs peg)
- ⚪ **USDe** $0.9994 (-0.06% vs peg)
- ⚪ **USDC** $0.9996 (-0.04% vs peg)
- ⚪ **PYUSD** $0.9998 (-0.02% vs peg)
- ⚪ **DAI** $1.0000 (+0.00% vs peg)

_Flags at ±0.3%. Small persistent discounts = redemption friction; large = panic. Tail risk on depegs is total loss - observation, not a trade._

## 6. Volatility spike (dislocation weather siren)
- ⚪ **BTC** 24h vol 49% vs 30d norm 78% (0.6x)
- ⚪ **ETH** 24h vol 48% vs 30d norm 81% (0.6x)

_>2x = markets dislocating; spreads widen and forced flows appear. Expect the momentum bot and basis gaps to behave unusually._

## 7. Funding persistence (days each perp has stayed crowded)
| Perp | Days crowded | Funding now | Worst seen |
|---|---|---|---|
| PF_NEARUSD | 2 | +45.1% | 132.4% |
| PF_MOVRUSD | 1 | +379.6% | 379.6% |
| PF_SOLUSD | 1 | -255.7% | 401.0% |
| PF_ZIGUSD | 1 | -46.6% | 46.6% |

**Resolved since last scan:** PF_HYPEUSD (crowded 1d, worst 995%), PF_RIVERUSD (crowded 1d, worst 72%), PF_UNIUSD (crowded 1d, worst 59%)

_Persistence separates blips from durable structural payments - the raw evidence file for the funding-harvest hypothesis._

---
_All data from free public endpoints (Kraken, Coinbase, Gemini, CoinGecko). Nothing here is financial advice; flags are conditions to research, not trades to take._
