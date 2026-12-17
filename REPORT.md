# Pond Scanner Report
**Scan time:** 2026-12-17 05:54 UTC

**Flags this scan:** 11 

## 1. Funding skew (crowded positioning)
| | Perp | Annualized funding | 24h vol |
|---|---|---|---|
| 🟢 | PF_SOLUSD | +820.8% | $933,143 |
| 🟢 | PF_MOVRUSD | -143.7% | $1,311,746 |
| 🟢 | PF_NEARUSD | -63.4% | $3,844,599 |
| 🟢 | PF_ICPUSD | -44.5% | $1,437,500 |
| ⚪ | PF_PONSUSD | +20.3% | $3,411,333 |
| ⚪ | PF_TRUMPUSD | -15.1% | $2,386,807 |
| ⚪ | PF_ZROUSD | +12.8% | $897,762 |
| ⚪ | PF_RIVERUSD | +12.4% | $3,796,650 |

_🟢 = crowd paying >30%/yr to hold a side. Historically mean-reverting; also a froth gauge. Rate math is approximate._

## 2. Cross-exchange basis (US venues)
- ⚪ **BTC** gap **0.005%** (gemini → coinbase) — coinbase: $44,994.15, kraken: $44,993.30, gemini: $44,991.99
- ⚪ **ETH** gap **0.134%** (gemini → kraken) — coinbase: $1,401.27, kraken: $1,401.28, gemini: $1,399.41

_Gaps under ~0.3% are normal noise/fees. Persistent large gaps usually mean withdrawal friction somewhere — information either way._

## 3. Small-coin radar (ranks ~250-500, whale-free zone)
| Coin | Rank | Mcap | 24h vol/mcap | 24h move |
|---|---|---|---|---|
| GenLayer (GEN) | #484 | $32.4M | 2.47x | +22.3% |
| Lombard (BARD) | #471 | $33.9M | 1.79x | +17.7% |
| Semicon Bull 3X ETF (bStocks Tokenized ETF) (SOXLB) | #376 | $49.2M | 1.35x | +18.6% |
| Notcoin (NOT) | #359 | $51.3M | 1.24x | +137.0% |
| Initia (INIT) | #388 | $46.5M | 1.14x | +28.4% |
| VeThor (VTHO) | #446 | $36.8M | 0.52x | -18.6% |

_⚠️ WATCHLIST ONLY. Volume spikes in small coins are often pumps, listings, or news. Research before touching; never a buy signal by itself._

## 4. Volatility regime (feeds your momentum bot)
- 🟢 **BTC: TRENDING** — efficiency ratio 0.43, realized vol 10d 68% vs 60d 65%
- 🟡 **ETH: MIXED** — efficiency ratio 0.32, realized vol 10d 60% vs 60d 65%

_TRENDING = momentum strategies feed well. CHOPPY = expect your momentum bot to sit in cash a lot (correct behavior)._

## 5. Stablecoin pegs (mechanical stress gauge)
- 🟢 **FDUSD** $0.9950 (-0.50% vs peg)
- ⚪ **USDT** $0.9990 (-0.10% vs peg)
- ⚪ **USDe** $0.9995 (-0.05% vs peg)
- ⚪ **USDC** $0.9995 (-0.05% vs peg)
- ⚪ **PYUSD** $1.0000 (-0.00% vs peg)
- ⚪ **DAI** $1.0000 (+0.00% vs peg)

_Flags at ±0.3%. Small persistent discounts = redemption friction; large = panic. Tail risk on depegs is total loss - observation, not a trade._

## 6. Volatility spike (dislocation weather siren)
- ⚪ **BTC** 24h vol 70% vs 30d norm 81% (0.9x)
- ⚪ **ETH** 24h vol 87% vs 30d norm 85% (1.0x)

_>2x = markets dislocating; spreads widen and forced flows appear. Expect the momentum bot and basis gaps to behave unusually._

## 7. Funding persistence (days each perp has stayed crowded)
| Perp | Days crowded | Funding now | Worst seen |
|---|---|---|---|
| PF_NEARUSD | 2 | -63.4% | 63.4% |
| PF_SOLUSD | 1 | +820.8% | 820.8% |
| PF_MOVRUSD | 1 | -143.7% | 143.7% |
| PF_ICPUSD | 1 | -44.5% | 44.5% |

_Persistence separates blips from durable structural payments - the raw evidence file for the funding-harvest hypothesis._

---
_All data from free public endpoints (Kraken, Coinbase, Gemini, CoinGecko). Nothing here is financial advice; flags are conditions to research, not trades to take._
