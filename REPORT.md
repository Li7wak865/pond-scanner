# Pond Scanner Report
**Scan time:** 2026-11-30 08:25 UTC

**Flags this scan:** 6 

## 1. Funding skew (crowded positioning)
| | Perp | Annualized funding | 24h vol |
|---|---|---|---|
| 🟢 | PF_SOLUSD | +363.8% | $563,968 |
| 🟢 | PF_TRUMPUSD | -48.7% | $1,530,800 |
| ⚪ | PF_DOTUSD | -12.4% | $1,111,240 |
| ⚪ | PF_LDOUSD | -9.7% | $5,996,396 |
| ⚪ | PF_FILUSD | +9.5% | $1,439,133 |
| ⚪ | PF_NEARUSD | +8.7% | $3,670,175 |
| ⚪ | PF_TIAUSD | -7.8% | $1,299,119 |
| ⚪ | PF_JUPUSD | -7.3% | $830,289 |

_🟢 = crowd paying >30%/yr to hold a side. Historically mean-reverting; also a froth gauge. Rate math is approximate._

## 2. Cross-exchange basis (US venues)
- ⚪ **BTC** gap **0.133%** (coinbase → gemini) — coinbase: $59,334.99, kraken: $59,350.40, gemini: $59,414.04
- ⚪ **ETH** gap **0.086%** (coinbase → gemini) — coinbase: $1,656.11, kraken: $1,656.19, gemini: $1,657.53

_Gaps under ~0.3% are normal noise/fees. Persistent large gaps usually mean withdrawal friction somewhere — information either way._

## 3. Small-coin radar (ranks ~250-500, whale-free zone)
| Coin | Rank | Mcap | 24h vol/mcap | 24h move |
|---|---|---|---|---|
| EVAA Protocol (EVAA) | #363 | $55.9M | 6.80x | +343.3% |
| Cash Cat (CASHCAT) | #349 | $58.3M | 0.78x | +37.6% |
| MarsCoin (MARSCOIN) | #497 | $35.1M | 0.52x | +31.2% |

_⚠️ WATCHLIST ONLY. Volume spikes in small coins are often pumps, listings, or news. Research before touching; never a buy signal by itself._

## 4. Volatility regime (feeds your momentum bot)
- 🟢 **BTC: TRENDING** — efficiency ratio 0.58, realized vol 10d 26% vs 60d 38%
- 🟢 **ETH: TRENDING** — efficiency ratio 0.50, realized vol 10d 32% vs 60d 51%

_TRENDING = momentum strategies feed well. CHOPPY = expect your momentum bot to sit in cash a lot (correct behavior)._

## 5. Stablecoin pegs (mechanical stress gauge)
- 🟢 **FDUSD** $0.9946 (-0.54% vs peg)
- ⚪ **USDT** $0.9993 (-0.07% vs peg)
- ⚪ **USDC** $0.9996 (-0.04% vs peg)
- ⚪ **USDe** $0.9998 (-0.02% vs peg)
- ⚪ **DAI** $1.0000 (+0.00% vs peg)
- ⚪ **PYUSD** $1.0000 (+0.00% vs peg)

_Flags at ±0.3%. Small persistent discounts = redemption friction; large = panic. Tail risk on depegs is total loss - observation, not a trade._

## 6. Volatility spike (dislocation weather siren)
- ⚪ **BTC** 24h vol 55% vs 30d norm 57% (1.0x)
- ⚪ **ETH** 24h vol 60% vs 30d norm 69% (0.9x)

_>2x = markets dislocating; spreads widen and forced flows appear. Expect the momentum bot and basis gaps to behave unusually._

## 7. Funding persistence (days each perp has stayed crowded)
| Perp | Days crowded | Funding now | Worst seen |
|---|---|---|---|
| PF_TRUMPUSD | 3 | -48.7% | 122.2% |
| PF_SOLUSD | 1 | +363.8% | 363.8% |

**Resolved since last scan:** PF_APTUSD (crowded 2d, worst 42%), PF_NEARUSD (crowded 3d, worst 121%), PF_CFGUSD (crowded 3d, worst 91%)

_Persistence separates blips from durable structural payments - the raw evidence file for the funding-harvest hypothesis._

---
_All data from free public endpoints (Kraken, Coinbase, Gemini, CoinGecko). Nothing here is financial advice; flags are conditions to research, not trades to take._
