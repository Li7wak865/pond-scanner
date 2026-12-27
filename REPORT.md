# Pond Scanner Report
**Scan time:** 2026-12-27 05:47 UTC

**Flags this scan:** 3 

## 1. Funding skew (crowded positioning)
| | Perp | Annualized funding | 24h vol |
|---|---|---|---|
| 🟢 | PF_MOVRUSD | +292.7% | $4,964,555 |
| 🟢 | PF_RIVERUSD | +114.2% | $1,160,543 |
| 🟢 | PF_DOTUSD | -33.4% | $4,956,672 |
| ⚪ | PF_CFGUSD | -19.0% | $973,950 |
| ⚪ | PF_NEARUSD | -18.7% | $798,050 |
| ⚪ | PF_ONDOUSD | -11.6% | $5,723,230 |
| ⚪ | PF_WLDUSD | -9.7% | $2,877,276 |
| ⚪ | PF_FILUSD | +8.7% | $2,021,933 |

_🟢 = crowd paying >30%/yr to hold a side. Historically mean-reverting; also a froth gauge. Rate math is approximate._

## 2. Cross-exchange basis (US venues)
- ⚪ **BTC** gap **0.019%** (gemini → coinbase) — coinbase: $49,229.23, kraken: $49,228.60, gemini: $49,219.84
- ⚪ **ETH** gap **0.008%** (kraken → coinbase) — coinbase: $1,577.93, kraken: $1,577.80, gemini: $1,577.80

_Gaps under ~0.3% are normal noise/fees. Persistent large gaps usually mean withdrawal friction somewhere — information either way._

## 3. Small-coin radar (ranks ~250-500, whale-free zone)
Nothing unusual. ⚪

## 4. Volatility regime (feeds your momentum bot)
- 🔴 **BTC: CHOPPY** — efficiency ratio 0.08, realized vol 10d 56% vs 60d 69%
- 🔴 **ETH: CHOPPY** — efficiency ratio 0.19, realized vol 10d 51% vs 60d 70%

_TRENDING = momentum strategies feed well. CHOPPY = expect your momentum bot to sit in cash a lot (correct behavior)._

## 5. Stablecoin pegs (mechanical stress gauge)
- ⚪ **FDUSD** $0.9972 (-0.28% vs peg)
- ⚪ **USDT** $0.9993 (-0.07% vs peg)
- ⚪ **PYUSD** $0.9997 (-0.03% vs peg)
- ⚪ **USDe** $0.9997 (-0.03% vs peg)
- ⚪ **USDC** $0.9997 (-0.03% vs peg)
- ⚪ **DAI** $1.0000 (+0.00% vs peg)

_Flags at ±0.3%. Small persistent discounts = redemption friction; large = panic. Tail risk on depegs is total loss - observation, not a trade._

## 6. Volatility spike (dislocation weather siren)
- ⚪ **BTC** 24h vol 33% vs 30d norm 78% (0.4x)
- ⚪ **ETH** 24h vol 28% vs 30d norm 81% (0.3x)

_>2x = markets dislocating; spreads widen and forced flows appear. Expect the momentum bot and basis gaps to behave unusually._

## 7. Funding persistence (days each perp has stayed crowded)
| Perp | Days crowded | Funding now | Worst seen |
|---|---|---|---|
| PF_MOVRUSD | 2 | +292.7% | 292.7% |
| PF_DOTUSD | 2 | -33.4% | 33.4% |
| PF_RIVERUSD | 1 | +114.2% | 114.2% |

**Resolved since last scan:** PF_SOLUSD (crowded 4d, worst 805%), PF_NEARUSD (crowded 2d, worst 52%)

_Persistence separates blips from durable structural payments - the raw evidence file for the funding-harvest hypothesis._

---
_All data from free public endpoints (Kraken, Coinbase, Gemini, CoinGecko). Nothing here is financial advice; flags are conditions to research, not trades to take._
