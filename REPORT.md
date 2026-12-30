# Pond Scanner Report
**Scan time:** 2026-12-30 06:31 UTC

**Flags this scan:** 7 

## 1. Funding skew (crowded positioning)
| | Perp | Annualized funding | 24h vol |
|---|---|---|---|
| 🟢 | PF_RIVERUSD | +241.5% | $4,373,760 |
| 🟢 | PF_UNIUSD | +95.3% | $709,049 |
| 🟢 | PF_NEARUSD | +59.0% | $3,684,627 |
| 🟢 | PF_RAYUSD | +41.0% | $507,639 |
| 🟢 | PF_GRASSUSD | -33.1% | $1,589,599 |
| ⚪ | PF_MOVRUSD | +27.7% | $2,208,311 |
| ⚪ | PF_XRPUSD | +18.6% | $11,945,324 |
| ⚪ | PF_SUIUSD | +14.6% | $4,562,244 |

_🟢 = crowd paying >30%/yr to hold a side. Historically mean-reverting; also a froth gauge. Rate math is approximate._

## 2. Cross-exchange basis (US venues)
- ⚪ **BTC** gap **0.017%** (coinbase → kraken) — coinbase: $48,715.81, kraken: $48,724.10, gemini: $48,722.00
- ⚪ **ETH** gap **0.155%** (gemini → kraken) — coinbase: $1,577.95, kraken: $1,578.90, gemini: $1,576.45

_Gaps under ~0.3% are normal noise/fees. Persistent large gaps usually mean withdrawal friction somewhere — information either way._

## 3. Small-coin radar (ranks ~250-500, whale-free zone)
| Coin | Rank | Mcap | 24h vol/mcap | 24h move |
|---|---|---|---|---|
| HOME (HOME) | #295 | $70.2M | 2.18x | +20.7% |

_⚠️ WATCHLIST ONLY. Volume spikes in small coins are often pumps, listings, or news. Research before touching; never a buy signal by itself._

## 4. Volatility regime (feeds your momentum bot)
- 🔴 **BTC: CHOPPY** — efficiency ratio 0.10, realized vol 10d 56% vs 60d 69%
- 🟡 **ETH: MIXED** — efficiency ratio 0.20, realized vol 10d 43% vs 60d 70%

_TRENDING = momentum strategies feed well. CHOPPY = expect your momentum bot to sit in cash a lot (correct behavior)._

## 5. Stablecoin pegs (mechanical stress gauge)
- 🟢 **FDUSD** $0.9964 (-0.36% vs peg)
- ⚪ **USDT** $0.9992 (-0.08% vs peg)
- ⚪ **USDe** $0.9996 (-0.04% vs peg)
- ⚪ **USDC** $0.9997 (-0.03% vs peg)
- ⚪ **PYUSD** $1.0000 (-0.00% vs peg)
- ⚪ **DAI** $1.0000 (+0.00% vs peg)

_Flags at ±0.3%. Small persistent discounts = redemption friction; large = panic. Tail risk on depegs is total loss - observation, not a trade._

## 6. Volatility spike (dislocation weather siren)
- ⚪ **BTC** 24h vol 43% vs 30d norm 77% (0.6x)
- ⚪ **ETH** 24h vol 51% vs 30d norm 80% (0.6x)

_>2x = markets dislocating; spreads widen and forced flows appear. Expect the momentum bot and basis gaps to behave unusually._

## 7. Funding persistence (days each perp has stayed crowded)
| Perp | Days crowded | Funding now | Worst seen |
|---|---|---|---|
| PF_RIVERUSD | 4 | +241.5% | 241.5% |
| PF_NEARUSD | 2 | +59.0% | 87.9% |
| PF_UNIUSD | 1 | +95.3% | 95.3% |
| PF_RAYUSD | 1 | +41.0% | 41.0% |
| PF_GRASSUSD | 1 | -33.1% | 33.1% |

_Persistence separates blips from durable structural payments - the raw evidence file for the funding-harvest hypothesis._

---
_All data from free public endpoints (Kraken, Coinbase, Gemini, CoinGecko). Nothing here is financial advice; flags are conditions to research, not trades to take._
