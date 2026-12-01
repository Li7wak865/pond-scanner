# Pond Scanner Report
**Scan time:** 2026-12-01 02:07 UTC

**Flags this scan:** 8 

## 1. Funding skew (crowded positioning)
| | Perp | Annualized funding | 24h vol |
|---|---|---|---|
| 🟢 | PF_NEARUSD | +66.9% | $2,582,765 |
| 🟢 | PF_TRUMPUSD | -34.4% | $1,802,065 |
| ⚪ | PF_TRXUSD | -23.2% | $1,251,882 |
| ⚪ | PF_XRPUSD | +16.6% | $7,778,661 |
| ⚪ | PF_LDOUSD | -16.6% | $7,883,618 |
| ⚪ | PF_PONSUSD | +12.6% | $5,399,622 |
| ⚪ | PF_CRVUSD | +12.4% | $4,757,087 |
| ⚪ | PF_PORTALUSD | +9.6% | $64,525,977 |

_🟢 = crowd paying >30%/yr to hold a side. Historically mean-reverting; also a froth gauge. Rate math is approximate._

## 2. Cross-exchange basis (US venues)
- ⚪ **BTC** gap **0.023%** (coinbase → gemini) — coinbase: $59,521.90, kraken: $59,533.30, gemini: $59,535.53
- ⚪ **ETH** gap **0.088%** (coinbase → gemini) — coinbase: $1,663.52, kraken: $1,663.77, gemini: $1,664.99

_Gaps under ~0.3% are normal noise/fees. Persistent large gaps usually mean withdrawal friction somewhere — information either way._

## 3. Small-coin radar (ranks ~250-500, whale-free zone)
| Coin | Rank | Mcap | 24h vol/mcap | 24h move |
|---|---|---|---|---|
| FIGHT (FIGHT) | #483 | $37.8M | 4.91x | +49.0% |
| Cash Cat (CASHCAT) | #344 | $60.4M | 1.42x | +17.8% |
| River (RIVER) | #381 | $51.9M | 0.91x | +147.3% |
| Sanctum (SANC) | #497 | $35.5M | 0.72x | +59.8% |
| Qtum (QTUM) | #296 | $74.7M | 0.71x | +16.1% |

_⚠️ WATCHLIST ONLY. Volume spikes in small coins are often pumps, listings, or news. Research before touching; never a buy signal by itself._

## 4. Volatility regime (feeds your momentum bot)
- 🟢 **BTC: TRENDING** — efficiency ratio 0.59, realized vol 10d 22% vs 60d 38%
- 🟢 **ETH: TRENDING** — efficiency ratio 0.49, realized vol 10d 22% vs 60d 51%

_TRENDING = momentum strategies feed well. CHOPPY = expect your momentum bot to sit in cash a lot (correct behavior)._

## 5. Stablecoin pegs (mechanical stress gauge)
- 🟢 **FDUSD** $0.9943 (-0.57% vs peg)
- ⚪ **USDT** $0.9990 (-0.10% vs peg)
- ⚪ **USDe** $0.9994 (-0.06% vs peg)
- ⚪ **USDC** $0.9995 (-0.05% vs peg)
- ⚪ **PYUSD** $0.9999 (-0.01% vs peg)
- ⚪ **DAI** $1.0000 (-0.00% vs peg)

_Flags at ±0.3%. Small persistent discounts = redemption friction; large = panic. Tail risk on depegs is total loss - observation, not a trade._

## 6. Volatility spike (dislocation weather siren)
- ⚪ **BTC** 24h vol 46% vs 30d norm 57% (0.8x)
- ⚪ **ETH** 24h vol 53% vs 30d norm 70% (0.8x)

_>2x = markets dislocating; spreads widen and forced flows appear. Expect the momentum bot and basis gaps to behave unusually._

## 7. Funding persistence (days each perp has stayed crowded)
| Perp | Days crowded | Funding now | Worst seen |
|---|---|---|---|
| PF_TRUMPUSD | 4 | -34.4% | 122.2% |
| PF_NEARUSD | 1 | +66.9% | 66.9% |

**Resolved since last scan:** PF_SOLUSD (crowded 2d, worst 364%)

_Persistence separates blips from durable structural payments - the raw evidence file for the funding-harvest hypothesis._

---
_All data from free public endpoints (Kraken, Coinbase, Gemini, CoinGecko). Nothing here is financial advice; flags are conditions to research, not trades to take._
