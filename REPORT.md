# Pond Scanner Report
**Scan time:** 2026-12-19 05:15 UTC

**Flags this scan:** 5 

## 1. Funding skew (crowded positioning)
| | Perp | Annualized funding | 24h vol |
|---|---|---|---|
| 🟢 | PF_MOVRUSD | -286.8% | $521,259 |
| 🟢 | PF_UNIUSD | -80.5% | $732,836 |
| 🟢 | PF_RIVERUSD | -75.1% | $4,041,311 |
| ⚪ | PF_TRUMPUSD | -19.7% | $1,162,789 |
| ⚪ | PF_XTZUSD | -14.4% | $1,683,631 |
| ⚪ | PF_CFGUSD | -13.6% | $506,040 |
| ⚪ | PF_TIAUSD | +10.9% | $1,457,084 |
| ⚪ | PF_APTUSD | +10.2% | $575,236 |

_🟢 = crowd paying >30%/yr to hold a side. Historically mean-reverting; also a froth gauge. Rate math is approximate._

## 2. Cross-exchange basis (US venues)
- ⚪ **BTC** gap **0.034%** (kraken → gemini) — coinbase: $46,870.68, kraken: $46,860.00, gemini: $46,876.00
- ⚪ **ETH** gap **0.287%** (gemini → coinbase) — coinbase: $1,552.45, kraken: $1,552.08, gemini: $1,548.00

_Gaps under ~0.3% are normal noise/fees. Persistent large gaps usually mean withdrawal friction somewhere — information either way._

## 3. Small-coin radar (ranks ~250-500, whale-free zone)
| Coin | Rank | Mcap | 24h vol/mcap | 24h move |
|---|---|---|---|---|
| Momentum (MMT) | #479 | $34.4M | 2.86x | +24.6% |
| Initia (INIT) | #309 | $66.8M | 0.98x | +20.6% |

_⚠️ WATCHLIST ONLY. Volume spikes in small coins are often pumps, listings, or news. Research before touching; never a buy signal by itself._

## 4. Volatility regime (feeds your momentum bot)
- 🟢 **BTC: TRENDING** — efficiency ratio 0.37, realized vol 10d 56% vs 60d 65%
- 🔴 **ETH: CHOPPY** — efficiency ratio 0.11, realized vol 10d 67% vs 60d 69%

_TRENDING = momentum strategies feed well. CHOPPY = expect your momentum bot to sit in cash a lot (correct behavior)._

## 5. Stablecoin pegs (mechanical stress gauge)
- ⚪ **FDUSD** $0.9982 (-0.18% vs peg)
- ⚪ **USDT** $0.9993 (-0.07% vs peg)
- ⚪ **USDe** $0.9995 (-0.05% vs peg)
- ⚪ **USDC** $0.9997 (-0.03% vs peg)
- ⚪ **PYUSD** $0.9999 (-0.01% vs peg)
- ⚪ **DAI** $1.0000 (+0.00% vs peg)

_Flags at ±0.3%. Small persistent discounts = redemption friction; large = panic. Tail risk on depegs is total loss - observation, not a trade._

## 6. Volatility spike (dislocation weather siren)
- ⚪ **BTC** 24h vol 61% vs 30d norm 82% (0.7x)
- ⚪ **ETH** 24h vol 86% vs 30d norm 86% (1.0x)

_>2x = markets dislocating; spreads widen and forced flows appear. Expect the momentum bot and basis gaps to behave unusually._

## 7. Funding persistence (days each perp has stayed crowded)
| Perp | Days crowded | Funding now | Worst seen |
|---|---|---|---|
| PF_MOVRUSD | 3 | -286.8% | 602.6% |
| PF_RIVERUSD | 2 | -75.1% | 75.1% |
| PF_UNIUSD | 1 | -80.5% | 80.5% |

**Resolved since last scan:** PF_SOLUSD (crowded 3d, worst 821%), PF_TRUMPUSD (crowded 2d, worst 66%), PF_NEARUSD (crowded 2d, worst 46%), PF_FILUSD (crowded 2d, worst 34%)

_Persistence separates blips from durable structural payments - the raw evidence file for the funding-harvest hypothesis._

---
_All data from free public endpoints (Kraken, Coinbase, Gemini, CoinGecko). Nothing here is financial advice; flags are conditions to research, not trades to take._
