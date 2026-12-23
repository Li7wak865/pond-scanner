# Pond Scanner Report
**Scan time:** 2026-12-23 13:51 UTC

**Flags this scan:** 7 

## 1. Funding skew (crowded positioning)
| | Perp | Annualized funding | 24h vol |
|---|---|---|---|
| 🟢 | PF_HYPEUSD | +994.8% | $536,667 |
| 🟢 | PF_SOLUSD | -382.5% | $1,235,978 |
| 🟢 | PF_MOVRUSD | +221.3% | $1,055,581 |
| 🟢 | PF_NEARUSD | +77.6% | $4,723,308 |
| 🟢 | PF_RIVERUSD | -72.5% | $3,744,692 |
| 🟢 | PF_UNIUSD | -57.9% | $584,555 |
| ⚪ | PF_TRUMPUSD | -24.8% | $602,752 |
| ⚪ | PF_WLDUSD | -20.4% | $6,058,888 |

_🟢 = crowd paying >30%/yr to hold a side. Historically mean-reverting; also a froth gauge. Rate math is approximate._

## 2. Cross-exchange basis (US venues)
- ⚪ **BTC** gap **0.042%** (coinbase → gemini) — coinbase: $46,781.15, kraken: $46,783.40, gemini: $46,800.71
- ⚪ **ETH** gap **0.065%** (coinbase → gemini) — coinbase: $1,504.05, kraken: $1,504.10, gemini: $1,505.03

_Gaps under ~0.3% are normal noise/fees. Persistent large gaps usually mean withdrawal friction somewhere — information either way._

## 3. Small-coin radar (ranks ~250-500, whale-free zone)
| Coin | Rank | Mcap | 24h vol/mcap | 24h move |
|---|---|---|---|---|
| HOME (HOME) | #474 | $34.1M | 3.85x | +21.5% |

_⚠️ WATCHLIST ONLY. Volume spikes in small coins are often pumps, listings, or news. Research before touching; never a buy signal by itself._

## 4. Volatility regime (feeds your momentum bot)
- 🔴 **BTC: CHOPPY** — efficiency ratio 0.17, realized vol 10d 61% vs 60d 68%
- 🔴 **ETH: CHOPPY** — efficiency ratio 0.10, realized vol 10d 73% vs 60d 70%

_TRENDING = momentum strategies feed well. CHOPPY = expect your momentum bot to sit in cash a lot (correct behavior)._

## 5. Stablecoin pegs (mechanical stress gauge)
- ⚪ **FDUSD** $0.9975 (-0.25% vs peg)
- ⚪ **USDT** $0.9991 (-0.09% vs peg)
- ⚪ **USDe** $0.9994 (-0.06% vs peg)
- ⚪ **USDC** $0.9995 (-0.05% vs peg)
- ⚪ **PYUSD** $0.9999 (-0.01% vs peg)
- ⚪ **DAI** $1.0000 (+0.00% vs peg)

_Flags at ±0.3%. Small persistent discounts = redemption friction; large = panic. Tail risk on depegs is total loss - observation, not a trade._

## 6. Volatility spike (dislocation weather siren)
- ⚪ **BTC** 24h vol 98% vs 30d norm 79% (1.3x)
- ⚪ **ETH** 24h vol 82% vs 30d norm 81% (1.0x)

_>2x = markets dislocating; spreads widen and forced flows appear. Expect the momentum bot and basis gaps to behave unusually._

## 7. Funding persistence (days each perp has stayed crowded)
| Perp | Days crowded | Funding now | Worst seen |
|---|---|---|---|
| PF_NEARUSD | 2 | +77.6% | 132.4% |
| PF_HYPEUSD | 1 | +994.8% | 994.8% |
| PF_SOLUSD | 1 | -382.5% | 401.0% |
| PF_MOVRUSD | 1 | +221.3% | 341.9% |
| PF_RIVERUSD | 1 | -72.5% | 72.5% |
| PF_UNIUSD | 1 | -57.9% | 58.7% |

_Persistence separates blips from durable structural payments - the raw evidence file for the funding-harvest hypothesis._

---
_All data from free public endpoints (Kraken, Coinbase, Gemini, CoinGecko). Nothing here is financial advice; flags are conditions to research, not trades to take._
