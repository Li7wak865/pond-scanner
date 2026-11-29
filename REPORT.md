# Pond Scanner Report
**Scan time:** 2026-11-29 20:32 UTC

**Flags this scan:** 6 

## 1. Funding skew (crowded positioning)
| | Perp | Annualized funding | 24h vol |
|---|---|---|---|
| 🟢 | PF_TRUMPUSD | -85.5% | $1,611,952 |
| 🟢 | PF_APTUSD | -41.7% | $1,222,929 |
| 🟢 | PF_NEARUSD | -39.3% | $3,203,372 |
| 🟢 | PF_CFGUSD | -36.1% | $710,370 |
| ⚪ | PF_TIAUSD | -13.6% | $1,295,548 |
| ⚪ | PF_DOTUSD | -12.1% | $1,059,518 |
| ⚪ | PF_SUIUSD | -11.2% | $2,307,419 |
| ⚪ | PF_ONDOUSD | -9.1% | $5,903,538 |

_🟢 = crowd paying >30%/yr to hold a side. Historically mean-reverting; also a froth gauge. Rate math is approximate._

## 2. Cross-exchange basis (US venues)
- ⚪ **BTC** gap **0.015%** (coinbase → gemini) — coinbase: $60,252.63, kraken: $60,257.40, gemini: $60,261.42
- ⚪ **ETH** gap **0.008%** (kraken → gemini) — coinbase: $1,664.36, kraken: $1,664.28, gemini: $1,664.42

_Gaps under ~0.3% are normal noise/fees. Persistent large gaps usually mean withdrawal friction somewhere — information either way._

## 3. Small-coin radar (ranks ~250-500, whale-free zone)
| Coin | Rank | Mcap | 24h vol/mcap | 24h move |
|---|---|---|---|---|
| EVAA Protocol (EVAA) | #441 | $42.2M | 7.07x | +140.8% |

_⚠️ WATCHLIST ONLY. Volume spikes in small coins are often pumps, listings, or news. Research before touching; never a buy signal by itself._

## 4. Volatility regime (feeds your momentum bot)
- 🟢 **BTC: TRENDING** — efficiency ratio 0.57, realized vol 10d 40% vs 60d 38%
- 🟢 **ETH: TRENDING** — efficiency ratio 0.53, realized vol 10d 56% vs 60d 51%

_TRENDING = momentum strategies feed well. CHOPPY = expect your momentum bot to sit in cash a lot (correct behavior)._

## 5. Stablecoin pegs (mechanical stress gauge)
- 🟢 **FDUSD** $0.9949 (-0.51% vs peg)
- ⚪ **USDT** $0.9993 (-0.07% vs peg)
- ⚪ **USDC** $0.9996 (-0.04% vs peg)
- ⚪ **USDe** $0.9999 (-0.01% vs peg)
- ⚪ **PYUSD** $1.0000 (-0.00% vs peg)
- ⚪ **DAI** $1.0000 (+0.00% vs peg)

_Flags at ±0.3%. Small persistent discounts = redemption friction; large = panic. Tail risk on depegs is total loss - observation, not a trade._

## 6. Volatility spike (dislocation weather siren)
- ⚪ **BTC** 24h vol 44% vs 30d norm 57% (0.8x)
- ⚪ **ETH** 24h vol 51% vs 30d norm 69% (0.7x)

_>2x = markets dislocating; spreads widen and forced flows appear. Expect the momentum bot and basis gaps to behave unusually._

## 7. Funding persistence (days each perp has stayed crowded)
| Perp | Days crowded | Funding now | Worst seen |
|---|---|---|---|
| PF_TRUMPUSD | 2 | -85.5% | 122.2% |
| PF_NEARUSD | 2 | -39.3% | 120.5% |
| PF_CFGUSD | 2 | -36.1% | 90.6% |
| PF_APTUSD | 1 | -41.7% | 41.7% |

_Persistence separates blips from durable structural payments - the raw evidence file for the funding-harvest hypothesis._

---
_All data from free public endpoints (Kraken, Coinbase, Gemini, CoinGecko). Nothing here is financial advice; flags are conditions to research, not trades to take._
