# Pond Scanner Report
**Scan time:** 2027-01-02 06:20 UTC

**Flags this scan:** 6 

## 1. Funding skew (crowded positioning)
| | Perp | Annualized funding | 24h vol |
|---|---|---|---|
| 🟢 | PF_NEARUSD | +46.4% | $7,082,254 |
| 🟢 | PF_RIVERUSD | +42.3% | $2,448,265 |
| 🟢 | PF_SOLUSD | +36.5% | $618,555 |
| 🟢 | PF_GRASSUSD | +33.4% | $1,604,925 |
| 🟢 | PF_SPXUSD | -33.1% | $927,652 |
| ⚪ | PF_ZROUSD | -22.0% | $700,294 |
| ⚪ | PF_WLDUSD | -21.3% | $6,097,926 |
| ⚪ | PF_DOTUSD | -17.6% | $15,147,511 |

_🟢 = crowd paying >30%/yr to hold a side. Historically mean-reverting; also a froth gauge. Rate math is approximate._

## 2. Cross-exchange basis (US venues)
- ⚪ **BTC** gap **0.042%** (coinbase → gemini) — coinbase: $46,876.15, kraken: $46,884.80, gemini: $46,896.00
- ⚪ **ETH** gap **0.039%** (coinbase → kraken) — coinbase: $1,525.29, kraken: $1,525.88, gemini: $1,525.79

_Gaps under ~0.3% are normal noise/fees. Persistent large gaps usually mean withdrawal friction somewhere — information either way._

## 3. Small-coin radar (ranks ~250-500, whale-free zone)
Nothing unusual. ⚪

## 4. Volatility regime (feeds your momentum bot)
- 🔴 **BTC: CHOPPY** — efficiency ratio 0.03, realized vol 10d 48% vs 60d 70%
- 🔴 **ETH: CHOPPY** — efficiency ratio 0.08, realized vol 10d 39% vs 60d 70%

_TRENDING = momentum strategies feed well. CHOPPY = expect your momentum bot to sit in cash a lot (correct behavior)._

## 5. Stablecoin pegs (mechanical stress gauge)
- 🟢 **FDUSD** $0.9925 (-0.75% vs peg)
- ⚪ **USDT** $0.9992 (-0.08% vs peg)
- ⚪ **USDe** $0.9994 (-0.06% vs peg)
- ⚪ **USDC** $0.9997 (-0.03% vs peg)
- ⚪ **DAI** $1.0000 (+0.00% vs peg)
- ⚪ **PYUSD** $1.0000 (+0.00% vs peg)

_Flags at ±0.3%. Small persistent discounts = redemption friction; large = panic. Tail risk on depegs is total loss - observation, not a trade._

## 6. Volatility spike (dislocation weather siren)
- ⚪ **BTC** 24h vol 55% vs 30d norm 77% (0.7x)
- ⚪ **ETH** 24h vol 59% vs 30d norm 79% (0.7x)

_>2x = markets dislocating; spreads widen and forced flows appear. Expect the momentum bot and basis gaps to behave unusually._

## 7. Funding persistence (days each perp has stayed crowded)
| Perp | Days crowded | Funding now | Worst seen |
|---|---|---|---|
| PF_RIVERUSD | 7 | +42.3% | 250.4% |
| PF_NEARUSD | 2 | +46.4% | 116.9% |
| PF_SOLUSD | 1 | +36.5% | 36.5% |
| PF_GRASSUSD | 1 | +33.4% | 33.4% |
| PF_SPXUSD | 1 | -33.1% | 33.1% |

**Resolved since last scan:** PF_ZROUSD (crowded 2d, worst 57%)

_Persistence separates blips from durable structural payments - the raw evidence file for the funding-harvest hypothesis._

---
_All data from free public endpoints (Kraken, Coinbase, Gemini, CoinGecko). Nothing here is financial advice; flags are conditions to research, not trades to take._
