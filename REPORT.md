# Pond Scanner Report
**Scan time:** 2026-12-27 13:20 UTC

**Flags this scan:** 5 

## 1. Funding skew (crowded positioning)
| | Perp | Annualized funding | 24h vol |
|---|---|---|---|
| 🟢 | PF_SOLUSD | +748.5% | $641,701 |
| 🟢 | PF_MOVRUSD | +92.4% | $4,257,671 |
| 🟢 | PF_NEARUSD | -49.8% | $1,050,534 |
| 🟢 | PF_UNIUSD | +36.2% | $541,906 |
| ⚪ | PF_CFGUSD | -23.4% | $1,159,470 |
| ⚪ | PF_DOTUSD | -19.2% | $4,581,515 |
| ⚪ | PF_XRPUSD | -13.7% | $5,519,571 |
| ⚪ | PF_WLDUSD | -11.9% | $2,153,838 |

_🟢 = crowd paying >30%/yr to hold a side. Historically mean-reverting; also a froth gauge. Rate math is approximate._

## 2. Cross-exchange basis (US venues)
- ⚪ **BTC** gap **0.017%** (gemini → coinbase) — coinbase: $49,790.00, kraken: $49,785.20, gemini: $49,781.52
- ⚪ **ETH** gap **0.050%** (kraken → gemini) — coinbase: $1,591.92, kraken: $1,591.91, gemini: $1,592.71

_Gaps under ~0.3% are normal noise/fees. Persistent large gaps usually mean withdrawal friction somewhere — information either way._

## 3. Small-coin radar (ranks ~250-500, whale-free zone)
Nothing unusual. ⚪

## 4. Volatility regime (feeds your momentum bot)
- 🔴 **BTC: CHOPPY** — efficiency ratio 0.10, realized vol 10d 56% vs 60d 69%
- 🟡 **ETH: MIXED** — efficiency ratio 0.20, realized vol 10d 51% vs 60d 70%

_TRENDING = momentum strategies feed well. CHOPPY = expect your momentum bot to sit in cash a lot (correct behavior)._

## 5. Stablecoin pegs (mechanical stress gauge)
- 🟢 **FDUSD** $0.9967 (-0.33% vs peg)
- ⚪ **USDT** $0.9994 (-0.06% vs peg)
- ⚪ **USDe** $0.9996 (-0.04% vs peg)
- ⚪ **USDC** $0.9997 (-0.03% vs peg)
- ⚪ **PYUSD** $0.9998 (-0.02% vs peg)
- ⚪ **DAI** $1.0000 (-0.00% vs peg)

_Flags at ±0.3%. Small persistent discounts = redemption friction; large = panic. Tail risk on depegs is total loss - observation, not a trade._

## 6. Volatility spike (dislocation weather siren)
- ⚪ **BTC** 24h vol 25% vs 30d norm 78% (0.3x)
- ⚪ **ETH** 24h vol 23% vs 30d norm 81% (0.3x)

_>2x = markets dislocating; spreads widen and forced flows appear. Expect the momentum bot and basis gaps to behave unusually._

## 7. Funding persistence (days each perp has stayed crowded)
| Perp | Days crowded | Funding now | Worst seen |
|---|---|---|---|
| PF_MOVRUSD | 2 | +92.4% | 292.7% |
| PF_SOLUSD | 1 | +748.5% | 748.5% |
| PF_NEARUSD | 1 | -49.8% | 49.8% |
| PF_UNIUSD | 1 | +36.2% | 36.2% |

**Resolved since last scan:** PF_RIVERUSD (crowded 1d, worst 114%), PF_DOTUSD (crowded 2d, worst 33%)

_Persistence separates blips from durable structural payments - the raw evidence file for the funding-harvest hypothesis._

---
_All data from free public endpoints (Kraken, Coinbase, Gemini, CoinGecko). Nothing here is financial advice; flags are conditions to research, not trades to take._
