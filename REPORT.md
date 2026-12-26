# Pond Scanner Report
**Scan time:** 2026-12-26 21:51 UTC

**Flags this scan:** 4 

## 1. Funding skew (crowded positioning)
| | Perp | Annualized funding | 24h vol |
|---|---|---|---|
| 🟢 | PF_SOLUSD | +694.1% | $673,874 |
| 🟢 | PF_MOVRUSD | +66.3% | $4,003,973 |
| 🟢 | PF_NEARUSD | -52.2% | $1,011,112 |
| 🟢 | PF_DOTUSD | -32.0% | $5,025,846 |
| ⚪ | PF_FILUSD | -13.6% | $2,799,719 |
| ⚪ | PF_ONDOUSD | -12.1% | $6,431,209 |
| ⚪ | PF_RIVERUSD | -11.6% | $1,210,084 |
| ⚪ | PF_PONSUSD | -8.4% | $1,469,853 |

_🟢 = crowd paying >30%/yr to hold a side. Historically mean-reverting; also a froth gauge. Rate math is approximate._

## 2. Cross-exchange basis (US venues)
- ⚪ **BTC** gap **0.025%** (gemini → kraken) — coinbase: $49,217.09, kraken: $49,218.60, gemini: $49,206.32
- ⚪ **ETH** gap **0.004%** (coinbase → kraken) — coinbase: $1,572.68, kraken: $1,572.75, gemini: $1,572.69

_Gaps under ~0.3% are normal noise/fees. Persistent large gaps usually mean withdrawal friction somewhere — information either way._

## 3. Small-coin radar (ranks ~250-500, whale-free zone)
Nothing unusual. ⚪

## 4. Volatility regime (feeds your momentum bot)
- 🔴 **BTC: CHOPPY** — efficiency ratio 0.11, realized vol 10d 56% vs 60d 69%
- 🔴 **ETH: CHOPPY** — efficiency ratio 0.19, realized vol 10d 58% vs 60d 70%

_TRENDING = momentum strategies feed well. CHOPPY = expect your momentum bot to sit in cash a lot (correct behavior)._

## 5. Stablecoin pegs (mechanical stress gauge)
- ⚪ **FDUSD** $0.9978 (-0.22% vs peg)
- ⚪ **USDT** $0.9994 (-0.06% vs peg)
- ⚪ **USDC** $0.9997 (-0.03% vs peg)
- ⚪ **USDe** $0.9997 (-0.03% vs peg)
- ⚪ **PYUSD** $0.9998 (-0.02% vs peg)
- ⚪ **DAI** $1.0000 (+0.00% vs peg)

_Flags at ±0.3%. Small persistent discounts = redemption friction; large = panic. Tail risk on depegs is total loss - observation, not a trade._

## 6. Volatility spike (dislocation weather siren)
- ⚪ **BTC** 24h vol 42% vs 30d norm 78% (0.5x)
- ⚪ **ETH** 24h vol 36% vs 30d norm 81% (0.4x)

_>2x = markets dislocating; spreads widen and forced flows appear. Expect the momentum bot and basis gaps to behave unusually._

## 7. Funding persistence (days each perp has stayed crowded)
| Perp | Days crowded | Funding now | Worst seen |
|---|---|---|---|
| PF_SOLUSD | 3 | +694.1% | 804.6% |
| PF_MOVRUSD | 1 | +66.3% | 74.5% |
| PF_NEARUSD | 1 | -52.2% | 52.2% |
| PF_DOTUSD | 1 | -32.0% | 32.0% |

**Resolved since last scan:** PF_RIVERUSD (crowded 3d, worst 178%)

_Persistence separates blips from durable structural payments - the raw evidence file for the funding-harvest hypothesis._

---
_All data from free public endpoints (Kraken, Coinbase, Gemini, CoinGecko). Nothing here is financial advice; flags are conditions to research, not trades to take._
