# Pond Scanner Report
**Scan time:** 2026-12-10 03:03 UTC

**Flags this scan:** 8 

## 1. Funding skew (crowded positioning)
| | Perp | Annualized funding | 24h vol |
|---|---|---|---|
| 🟢 | PF_SOLUSD | +474.9% | $1,043,155 |
| 🟢 | PF_NEARUSD | -55.6% | $5,257,784 |
| 🟢 | PF_UNIUSD | -55.3% | $710,493 |
| ⚪ | PF_RIVERUSD | +29.2% | $2,916,780 |
| ⚪ | PF_IOTXUSD | -25.3% | $281,695,500 |
| ⚪ | PF_ZROUSD | -22.6% | $571,219 |
| ⚪ | PF_APTUSD | -15.6% | $1,327,636 |
| ⚪ | PF_TRUMPUSD | -14.7% | $592,787 |

_🟢 = crowd paying >30%/yr to hold a side. Historically mean-reverting; also a froth gauge. Rate math is approximate._

## 2. Cross-exchange basis (US venues)
- ⚪ **BTC** gap **0.051%** (coinbase → gemini) — coinbase: $48,913.02, kraken: $48,918.50, gemini: $48,938.00
- ⚪ **ETH** gap **0.045%** (gemini → kraken) — coinbase: $1,480.66, kraken: $1,480.92, gemini: $1,480.25

_Gaps under ~0.3% are normal noise/fees. Persistent large gaps usually mean withdrawal friction somewhere — information either way._

## 3. Small-coin radar (ranks ~250-500, whale-free zone)
| Coin | Rank | Mcap | 24h vol/mcap | 24h move |
|---|---|---|---|---|
| OpenEden (EDEN) | #397 | $45.7M | 3.76x | +22.6% |
| Allora (ALLO) | #318 | $63.0M | 1.78x | +31.1% |
| IoTeX (IOTX) | #426 | $41.2M | 1.34x | +132.2% |
| ZetaChain (ZETA) | #342 | $56.8M | 0.62x | -48.6% |

_⚠️ WATCHLIST ONLY. Volume spikes in small coins are often pumps, listings, or news. Research before touching; never a buy signal by itself._

## 4. Volatility regime (feeds your momentum bot)
- 🟡 **BTC: MIXED** — efficiency ratio 0.30, realized vol 10d 124% vs 60d 63%
- 🔴 **ETH: CHOPPY** — efficiency ratio 0.17, realized vol 10d 101% vs 60d 64%

_TRENDING = momentum strategies feed well. CHOPPY = expect your momentum bot to sit in cash a lot (correct behavior)._

## 5. Stablecoin pegs (mechanical stress gauge)
- 🟢 **FDUSD** $0.9964 (-0.36% vs peg)
- ⚪ **USDe** $0.9996 (-0.04% vs peg)
- ⚪ **USDT** $0.9998 (-0.02% vs peg)
- ⚪ **USDC** $0.9999 (-0.01% vs peg)
- ⚪ **PYUSD** $0.9999 (-0.01% vs peg)
- ⚪ **DAI** $1.0000 (+0.00% vs peg)

_Flags at ±0.3%. Small persistent discounts = redemption friction; large = panic. Tail risk on depegs is total loss - observation, not a trade._

## 6. Volatility spike (dislocation weather siren)
- ⚪ **BTC** 24h vol 88% vs 30d norm 80% (1.1x)
- ⚪ **ETH** 24h vol 97% vs 30d norm 87% (1.1x)

_>2x = markets dislocating; spreads widen and forced flows appear. Expect the momentum bot and basis gaps to behave unusually._

## 7. Funding persistence (days each perp has stayed crowded)
| Perp | Days crowded | Funding now | Worst seen |
|---|---|---|---|
| PF_NEARUSD | 5 | -55.6% | 102.8% |
| PF_SOLUSD | 1 | +474.9% | 474.9% |
| PF_UNIUSD | 1 | -55.3% | 55.3% |

**Resolved since last scan:** PF_RIVERUSD (crowded 7d, worst 200%)

_Persistence separates blips from durable structural payments - the raw evidence file for the funding-harvest hypothesis._

---
_All data from free public endpoints (Kraken, Coinbase, Gemini, CoinGecko). Nothing here is financial advice; flags are conditions to research, not trades to take._
