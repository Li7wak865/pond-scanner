# Pond Scanner Report
**Scan time:** 2026-12-09 11:25 UTC

**Flags this scan:** 5 

## 1. Funding skew (crowded positioning)
| | Perp | Annualized funding | 24h vol |
|---|---|---|---|
| 🟢 | PF_RIVERUSD | -140.5% | $8,433,792 |
| 🟢 | PF_NEARUSD | -62.6% | $2,965,540 |
| ⚪ | PF_WLDUSD | -19.1% | $1,500,152 |
| ⚪ | PF_DOTUSD | -15.9% | $3,444,055 |
| ⚪ | PF_TRUMPUSD | -14.9% | $584,836 |
| ⚪ | PF_APEUSD | -11.2% | $5,107,515 |
| ⚪ | PF_TRXUSD | +8.2% | $1,358,727 |
| ⚪ | PF_ONDOUSD | -8.1% | $8,868,354 |

_🟢 = crowd paying >30%/yr to hold a side. Historically mean-reverting; also a froth gauge. Rate math is approximate._

## 2. Cross-exchange basis (US venues)
- ⚪ **BTC** gap **0.041%** (gemini → kraken) — coinbase: $48,512.77, kraken: $48,520.80, gemini: $48,500.87
- ⚪ **ETH** gap **0.212%** (gemini → kraken) — coinbase: $1,445.56, kraken: $1,445.65, gemini: $1,442.59

_Gaps under ~0.3% are normal noise/fees. Persistent large gaps usually mean withdrawal friction somewhere — information either way._

## 3. Small-coin radar (ranks ~250-500, whale-free zone)
| Coin | Rank | Mcap | 24h vol/mcap | 24h move |
|---|---|---|---|---|
| OpenEden (EDEN) | #345 | $56.6M | 4.66x | +99.4% |
| ZetaChain (ZETA) | #285 | $72.2M | 1.61x | -51.2% |

_⚠️ WATCHLIST ONLY. Volume spikes in small coins are often pumps, listings, or news. Research before touching; never a buy signal by itself._

## 4. Volatility regime (feeds your momentum bot)
- 🟢 **BTC: TRENDING** — efficiency ratio 0.41, realized vol 10d 116% vs 60d 60%
- 🟢 **ETH: TRENDING** — efficiency ratio 0.37, realized vol 10d 94% vs 60d 62%

_TRENDING = momentum strategies feed well. CHOPPY = expect your momentum bot to sit in cash a lot (correct behavior)._

## 5. Stablecoin pegs (mechanical stress gauge)
- 🟢 **FDUSD** $0.9962 (-0.38% vs peg)
- ⚪ **USDT** $0.9996 (-0.04% vs peg)
- ⚪ **USDe** $0.9996 (-0.04% vs peg)
- ⚪ **USDC** $0.9998 (-0.02% vs peg)
- ⚪ **DAI** $0.9999 (-0.01% vs peg)
- ⚪ **PYUSD** $1.0000 (+0.00% vs peg)

_Flags at ±0.3%. Small persistent discounts = redemption friction; large = panic. Tail risk on depegs is total loss - observation, not a trade._

## 6. Volatility spike (dislocation weather siren)
- ⚪ **BTC** 24h vol 77% vs 30d norm 79% (1.0x)
- ⚪ **ETH** 24h vol 71% vs 30d norm 85% (0.8x)

_>2x = markets dislocating; spreads widen and forced flows appear. Expect the momentum bot and basis gaps to behave unusually._

## 7. Funding persistence (days each perp has stayed crowded)
| Perp | Days crowded | Funding now | Worst seen |
|---|---|---|---|
| PF_RIVERUSD | 6 | -140.5% | 200.1% |
| PF_NEARUSD | 4 | -62.6% | 102.8% |

**Resolved since last scan:** PF_TRUMPUSD (crowded 2d, worst 42%)

_Persistence separates blips from durable structural payments - the raw evidence file for the funding-harvest hypothesis._

---
_All data from free public endpoints (Kraken, Coinbase, Gemini, CoinGecko). Nothing here is financial advice; flags are conditions to research, not trades to take._
