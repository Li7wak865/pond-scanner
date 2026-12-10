# Pond Scanner Report
**Scan time:** 2026-12-10 22:47 UTC

**Flags this scan:** 8 

## 1. Funding skew (crowded positioning)
| | Perp | Annualized funding | 24h vol |
|---|---|---|---|
| 🟢 | PF_SOLUSD | +109.5% | $774,542 |
| 🟢 | PF_RIVERUSD | -58.5% | $3,735,811 |
| 🟢 | PF_TRUMPUSD | -49.3% | $2,080,991 |
| ⚪ | PF_APEUSD | -22.8% | $8,249,446 |
| ⚪ | PF_VIRTUALUSD | -21.9% | $1,508,182 |
| ⚪ | PF_NEARUSD | -21.9% | $2,885,340 |
| ⚪ | PF_TRXUSD | -16.1% | $1,112,707 |
| ⚪ | PF_DOTUSD | -13.8% | $4,187,366 |

_🟢 = crowd paying >30%/yr to hold a side. Historically mean-reverting; also a froth gauge. Rate math is approximate._

## 2. Cross-exchange basis (US venues)
- ⚪ **BTC** gap **0.033%** (coinbase → gemini) — coinbase: $47,023.46, kraken: $47,034.10, gemini: $47,039.06
- ⚪ **ETH** gap **0.033%** (gemini → kraken) — coinbase: $1,449.23, kraken: $1,449.55, gemini: $1,449.07

_Gaps under ~0.3% are normal noise/fees. Persistent large gaps usually mean withdrawal friction somewhere — information either way._

## 3. Small-coin radar (ranks ~250-500, whale-free zone)
| Coin | Rank | Mcap | 24h vol/mcap | 24h move |
|---|---|---|---|---|
| OpenEden (EDEN) | #375 | $49.2M | 2.54x | +16.1% |
| Semicon Bull 3X ETF (bStocks Tokenized ETF) (SOXLB) | #297 | $67.4M | 1.11x | -19.6% |
| Allora (ALLO) | #345 | $54.7M | 0.78x | -23.5% |
| Pons (PONS) | #284 | $71.9M | 0.63x | -19.8% |
| Nervos Network (CKB) | #273 | $75.1M | 0.50x | +16.3% |

_⚠️ WATCHLIST ONLY. Volume spikes in small coins are often pumps, listings, or news. Research before touching; never a buy signal by itself._

## 4. Volatility regime (feeds your momentum bot)
- 🟡 **BTC: MIXED** — efficiency ratio 0.34, realized vol 10d 127% vs 60d 64%
- 🟡 **ETH: MIXED** — efficiency ratio 0.21, realized vol 10d 103% vs 60d 64%

_TRENDING = momentum strategies feed well. CHOPPY = expect your momentum bot to sit in cash a lot (correct behavior)._

## 5. Stablecoin pegs (mechanical stress gauge)
- ⚪ **FDUSD** $0.9986 (-0.14% vs peg)
- ⚪ **USDT** $0.9994 (-0.06% vs peg)
- ⚪ **USDe** $0.9995 (-0.05% vs peg)
- ⚪ **USDC** $0.9997 (-0.03% vs peg)
- ⚪ **PYUSD** $0.9998 (-0.02% vs peg)
- ⚪ **DAI** $1.0000 (-0.00% vs peg)

_Flags at ±0.3%. Small persistent discounts = redemption friction; large = panic. Tail risk on depegs is total loss - observation, not a trade._

## 6. Volatility spike (dislocation weather siren)
- ⚪ **BTC** 24h vol 63% vs 30d norm 81% (0.8x)
- ⚪ **ETH** 24h vol 61% vs 30d norm 86% (0.7x)

_>2x = markets dislocating; spreads widen and forced flows appear. Expect the momentum bot and basis gaps to behave unusually._

## 7. Funding persistence (days each perp has stayed crowded)
| Perp | Days crowded | Funding now | Worst seen |
|---|---|---|---|
| PF_SOLUSD | 1 | +109.5% | 474.9% |
| PF_RIVERUSD | 1 | -58.5% | 58.5% |
| PF_TRUMPUSD | 1 | -49.3% | 49.3% |

**Resolved since last scan:** PF_NEARUSD (crowded 5d, worst 103%), PF_UNIUSD (crowded 1d, worst 55%)

_Persistence separates blips from durable structural payments - the raw evidence file for the funding-harvest hypothesis._

---
_All data from free public endpoints (Kraken, Coinbase, Gemini, CoinGecko). Nothing here is financial advice; flags are conditions to research, not trades to take._
