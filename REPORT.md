# Pond Scanner Report
**Scan time:** 2026-12-18 12:48 UTC

**Flags this scan:** 4 

## 1. Funding skew (crowded positioning)
| | Perp | Annualized funding | 24h vol |
|---|---|---|---|
| 🟢 | PF_MOVRUSD | -106.9% | $1,243,893 |
| 🟢 | PF_TRUMPUSD | -56.1% | $1,393,465 |
| 🟢 | PF_SOLUSD | -36.5% | $681,217 |
| ⚪ | PF_NEARUSD | +24.4% | $2,525,984 |
| ⚪ | PF_MNTUSD | -20.0% | $808,630 |
| ⚪ | PF_TRXUSD | +14.6% | $1,190,963 |
| ⚪ | PF_JTOUSD | -14.2% | $691,523 |
| ⚪ | PF_VIRTUALUSD | -11.6% | $1,171,778 |

_🟢 = crowd paying >30%/yr to hold a side. Historically mean-reverting; also a froth gauge. Rate math is approximate._

## 2. Cross-exchange basis (US venues)
- ⚪ **BTC** gap **0.023%** (coinbase → gemini) — coinbase: $44,458.96, kraken: $44,461.20, gemini: $44,469.04
- ⚪ **ETH** gap **0.096%** (kraken → gemini) — coinbase: $1,436.85, kraken: $1,436.82, gemini: $1,438.20

_Gaps under ~0.3% are normal noise/fees. Persistent large gaps usually mean withdrawal friction somewhere — information either way._

## 3. Small-coin radar (ranks ~250-500, whale-free zone)
| Coin | Rank | Mcap | 24h vol/mcap | 24h move |
|---|---|---|---|---|
| Initia (INIT) | #345 | $56.3M | 1.27x | +24.0% |

_⚠️ WATCHLIST ONLY. Volume spikes in small coins are often pumps, listings, or news. Research before touching; never a buy signal by itself._

## 4. Volatility regime (feeds your momentum bot)
- 🟢 **BTC: TRENDING** — efficiency ratio 0.43, realized vol 10d 67% vs 60d 65%
- 🟡 **ETH: MIXED** — efficiency ratio 0.25, realized vol 10d 66% vs 60d 67%

_TRENDING = momentum strategies feed well. CHOPPY = expect your momentum bot to sit in cash a lot (correct behavior)._

## 5. Stablecoin pegs (mechanical stress gauge)
- ⚪ **FDUSD** $0.9970 (-0.30% vs peg)
- ⚪ **USDT** $0.9990 (-0.10% vs peg)
- ⚪ **USDe** $0.9992 (-0.08% vs peg)
- ⚪ **USDC** $0.9995 (-0.05% vs peg)
- ⚪ **DAI** $0.9998 (-0.02% vs peg)
- ⚪ **PYUSD** $1.0000 (+0.00% vs peg)

_Flags at ±0.3%. Small persistent discounts = redemption friction; large = panic. Tail risk on depegs is total loss - observation, not a trade._

## 6. Volatility spike (dislocation weather siren)
- ⚪ **BTC** 24h vol 68% vs 30d norm 82% (0.8x)
- ⚪ **ETH** 24h vol 87% vs 30d norm 85% (1.0x)

_>2x = markets dislocating; spreads widen and forced flows appear. Expect the momentum bot and basis gaps to behave unusually._

## 7. Funding persistence (days each perp has stayed crowded)
| Perp | Days crowded | Funding now | Worst seen |
|---|---|---|---|
| PF_MOVRUSD | 2 | -106.9% | 602.6% |
| PF_SOLUSD | 2 | -36.5% | 820.8% |
| PF_TRUMPUSD | 1 | -56.1% | 56.1% |

**Resolved since last scan:** PF_HYPEUSD (crowded 1d, worst 465%), PF_RIVERUSD (crowded 1d, worst 77%), PF_MNTUSD (crowded 1d, worst 46%)

_Persistence separates blips from durable structural payments - the raw evidence file for the funding-harvest hypothesis._

---
_All data from free public endpoints (Kraken, Coinbase, Gemini, CoinGecko). Nothing here is financial advice; flags are conditions to research, not trades to take._
