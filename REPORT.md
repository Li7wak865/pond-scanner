# Pond Scanner Report
**Scan time:** 2027-01-01 19:53 UTC

**Flags this scan:** 5 

## 1. Funding skew (crowded positioning)
| | Perp | Annualized funding | 24h vol |
|---|---|---|---|
| 🟢 | PF_NEARUSD | -116.9% | $4,872,678 |
| 🟢 | PF_RIVERUSD | +91.5% | $2,013,084 |
| 🟢 | PF_ZROUSD | +56.7% | $632,029 |
| ⚪ | PF_TIAUSD | +19.9% | $1,523,804 |
| ⚪ | PF_FILUSD | -15.2% | $709,922 |
| ⚪ | PF_XRPUSD | -13.5% | $8,010,770 |
| ⚪ | PF_DOTUSD | +10.6% | $15,350,303 |
| ⚪ | PF_VIRTUALUSD | +9.2% | $807,131 |

_🟢 = crowd paying >30%/yr to hold a side. Historically mean-reverting; also a froth gauge. Rate math is approximate._

## 2. Cross-exchange basis (US venues)
- ⚪ **BTC** gap **0.012%** (coinbase → gemini) — coinbase: $49,052.23, kraken: $49,053.60, gemini: $49,058.00
- ⚪ **ETH** gap **0.017%** (coinbase → gemini) — coinbase: $1,609.30, kraken: $1,609.52, gemini: $1,609.58

_Gaps under ~0.3% are normal noise/fees. Persistent large gaps usually mean withdrawal friction somewhere — information either way._

## 3. Small-coin radar (ranks ~250-500, whale-free zone)
| Coin | Rank | Mcap | 24h vol/mcap | 24h move |
|---|---|---|---|---|
| MetaDAO (META) | #341 | $57.5M | 0.56x | +16.3% |

_⚠️ WATCHLIST ONLY. Volume spikes in small coins are often pumps, listings, or news. Research before touching; never a buy signal by itself._

## 4. Volatility regime (feeds your momentum bot)
- 🔴 **BTC: CHOPPY** — efficiency ratio 0.07, realized vol 10d 43% vs 60d 69%
- 🟡 **ETH: MIXED** — efficiency ratio 0.23, realized vol 10d 33% vs 60d 70%

_TRENDING = momentum strategies feed well. CHOPPY = expect your momentum bot to sit in cash a lot (correct behavior)._

## 5. Stablecoin pegs (mechanical stress gauge)
- 🟢 **FDUSD** $0.9961 (-0.39% vs peg)
- ⚪ **USDT** $0.9992 (-0.08% vs peg)
- ⚪ **USDe** $0.9995 (-0.05% vs peg)
- ⚪ **USDC** $0.9998 (-0.02% vs peg)
- ⚪ **DAI** $1.0000 (+0.00% vs peg)
- ⚪ **PYUSD** $1.0000 (+0.00% vs peg)

_Flags at ±0.3%. Small persistent discounts = redemption friction; large = panic. Tail risk on depegs is total loss - observation, not a trade._

## 6. Volatility spike (dislocation weather siren)
- ⚪ **BTC** 24h vol 32% vs 30d norm 77% (0.4x)
- ⚪ **ETH** 24h vol 40% vs 30d norm 80% (0.5x)

_>2x = markets dislocating; spreads widen and forced flows appear. Expect the momentum bot and basis gaps to behave unusually._

## 7. Funding persistence (days each perp has stayed crowded)
| Perp | Days crowded | Funding now | Worst seen |
|---|---|---|---|
| PF_RIVERUSD | 6 | +91.5% | 250.4% |
| PF_NEARUSD | 1 | -116.9% | 116.9% |
| PF_ZROUSD | 1 | +56.7% | 56.7% |

**Resolved since last scan:** PF_SOLUSD (crowded 3d, worst 965%)

_Persistence separates blips from durable structural payments - the raw evidence file for the funding-harvest hypothesis._

---
_All data from free public endpoints (Kraken, Coinbase, Gemini, CoinGecko). Nothing here is financial advice; flags are conditions to research, not trades to take._
