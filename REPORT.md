# Pond Scanner Report
**Scan time:** 2026-12-24 06:07 UTC

**Flags this scan:** 5 

## 1. Funding skew (crowded positioning)
| | Perp | Annualized funding | 24h vol |
|---|---|---|---|
| 🟢 | PF_SOLUSD | +860.8% | $720,071 |
| 🟢 | PF_MOVRUSD | +185.5% | $1,613,759 |
| 🟢 | PF_UNIUSD | +54.5% | $566,118 |
| 🟢 | PF_NEARUSD | +44.8% | $1,665,934 |
| 🟢 | PF_ZIGUSD | -38.1% | $1,553,534 |
| ⚪ | PF_RIVERUSD | -25.0% | $2,856,901 |
| ⚪ | PF_BATUSD | -15.8% | $1,819,614 |
| ⚪ | PF_KAITOUSD | +10.1% | $2,492,450 |

_🟢 = crowd paying >30%/yr to hold a side. Historically mean-reverting; also a froth gauge. Rate math is approximate._

## 2. Cross-exchange basis (US venues)
- ⚪ **BTC** gap **0.033%** (gemini → kraken) — coinbase: $47,673.34, kraken: $47,675.80, gemini: $47,660.30
- ⚪ **ETH** gap **0.111%** (kraken → gemini) — coinbase: $1,541.44, kraken: $1,541.00, gemini: $1,542.71

_Gaps under ~0.3% are normal noise/fees. Persistent large gaps usually mean withdrawal friction somewhere — information either way._

## 3. Small-coin radar (ranks ~250-500, whale-free zone)
Nothing unusual. ⚪

## 4. Volatility regime (feeds your momentum bot)
- 🔴 **BTC: CHOPPY** — efficiency ratio 0.08, realized vol 10d 56% vs 60d 68%
- 🔴 **ETH: CHOPPY** — efficiency ratio 0.15, realized vol 10d 59% vs 60d 70%

_TRENDING = momentum strategies feed well. CHOPPY = expect your momentum bot to sit in cash a lot (correct behavior)._

## 5. Stablecoin pegs (mechanical stress gauge)
- ⚪ **FDUSD** $0.9972 (-0.28% vs peg)
- ⚪ **USDT** $0.9991 (-0.09% vs peg)
- ⚪ **USDe** $0.9994 (-0.06% vs peg)
- ⚪ **USDC** $0.9997 (-0.03% vs peg)
- ⚪ **PYUSD** $0.9998 (-0.02% vs peg)
- ⚪ **DAI** $1.0000 (+0.00% vs peg)

_Flags at ±0.3%. Small persistent discounts = redemption friction; large = panic. Tail risk on depegs is total loss - observation, not a trade._

## 6. Volatility spike (dislocation weather siren)
- ⚪ **BTC** 24h vol 35% vs 30d norm 78% (0.4x)
- ⚪ **ETH** 24h vol 39% vs 30d norm 81% (0.5x)

_>2x = markets dislocating; spreads widen and forced flows appear. Expect the momentum bot and basis gaps to behave unusually._

## 7. Funding persistence (days each perp has stayed crowded)
| Perp | Days crowded | Funding now | Worst seen |
|---|---|---|---|
| PF_NEARUSD | 3 | +44.8% | 132.4% |
| PF_SOLUSD | 2 | +860.8% | 860.8% |
| PF_MOVRUSD | 2 | +185.5% | 379.6% |
| PF_ZIGUSD | 2 | -38.1% | 46.6% |
| PF_UNIUSD | 1 | +54.5% | 54.5% |

_Persistence separates blips from durable structural payments - the raw evidence file for the funding-harvest hypothesis._

---
_All data from free public endpoints (Kraken, Coinbase, Gemini, CoinGecko). Nothing here is financial advice; flags are conditions to research, not trades to take._
