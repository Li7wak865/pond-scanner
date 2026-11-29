# Pond Scanner Report
**Scan time:** 2026-11-29 07:29 UTC

**Flags this scan:** 5 

## 1. Funding skew (crowded positioning)
| | Perp | Annualized funding | 24h vol |
|---|---|---|---|
| 🟢 | PF_CFGUSD | -85.6% | $1,129,720 |
| 🟢 | PF_TRUMPUSD | -48.3% | $2,732,995 |
| 🟢 | PF_NEARUSD | -31.8% | $1,631,820 |
| ⚪ | PF_TIAUSD | -15.8% | $716,696 |
| ⚪ | PF_XRPUSD | -15.7% | $4,059,073 |
| ⚪ | PF_DOTUSD | -13.0% | $1,273,499 |
| ⚪ | PF_FILUSD | -11.5% | $1,195,892 |
| ⚪ | PF_LDOUSD | +11.4% | $6,924,708 |

_🟢 = crowd paying >30%/yr to hold a side. Historically mean-reverting; also a froth gauge. Rate math is approximate._

## 2. Cross-exchange basis (US venues)
- ⚪ **BTC** gap **0.029%** (coinbase → kraken) — coinbase: $59,513.96, kraken: $59,531.00, gemini: $59,526.35
- ⚪ **ETH** gap **0.018%** (gemini → kraken) — coinbase: $1,651.17, kraken: $1,651.27, gemini: $1,650.97

_Gaps under ~0.3% are normal noise/fees. Persistent large gaps usually mean withdrawal friction somewhere — information either way._

## 3. Small-coin radar (ranks ~250-500, whale-free zone)
| Coin | Rank | Mcap | 24h vol/mcap | 24h move |
|---|---|---|---|---|
| HeyElsa (ELSA) | #499 | $34.6M | 0.60x | +18.6% |

_⚠️ WATCHLIST ONLY. Volume spikes in small coins are often pumps, listings, or news. Research before touching; never a buy signal by itself._

## 4. Volatility regime (feeds your momentum bot)
- 🟢 **BTC: TRENDING** — efficiency ratio 0.62, realized vol 10d 39% vs 60d 38%
- 🟢 **ETH: TRENDING** — efficiency ratio 0.56, realized vol 10d 56% vs 60d 51%

_TRENDING = momentum strategies feed well. CHOPPY = expect your momentum bot to sit in cash a lot (correct behavior)._

## 5. Stablecoin pegs (mechanical stress gauge)
- 🟢 **FDUSD** $0.9950 (-0.50% vs peg)
- ⚪ **USDT** $0.9994 (-0.06% vs peg)
- ⚪ **USDe** $0.9998 (-0.02% vs peg)
- ⚪ **USDC** $0.9998 (-0.02% vs peg)
- ⚪ **PYUSD** $0.9998 (-0.02% vs peg)
- ⚪ **DAI** $1.0000 (+0.00% vs peg)

_Flags at ±0.3%. Small persistent discounts = redemption friction; large = panic. Tail risk on depegs is total loss - observation, not a trade._

## 6. Volatility spike (dislocation weather siren)
- ⚪ **BTC** 24h vol 22% vs 30d norm 56% (0.4x)
- ⚪ **ETH** 24h vol 23% vs 30d norm 69% (0.3x)

_>2x = markets dislocating; spreads widen and forced flows appear. Expect the momentum bot and basis gaps to behave unusually._

## 7. Funding persistence (days each perp has stayed crowded)
| Perp | Days crowded | Funding now | Worst seen |
|---|---|---|---|
| PF_CFGUSD | 2 | -85.6% | 90.6% |
| PF_TRUMPUSD | 2 | -48.3% | 122.2% |
| PF_NEARUSD | 2 | -31.8% | 120.5% |

_Persistence separates blips from durable structural payments - the raw evidence file for the funding-harvest hypothesis._

---
_All data from free public endpoints (Kraken, Coinbase, Gemini, CoinGecko). Nothing here is financial advice; flags are conditions to research, not trades to take._
