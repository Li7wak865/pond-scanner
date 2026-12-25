# Pond Scanner Report
**Scan time:** 2026-12-25 13:49 UTC

**Flags this scan:** 8 

## 1. Funding skew (crowded positioning)
| | Perp | Annualized funding | 24h vol |
|---|---|---|---|
| 🟢 | PF_SOLUSD | -783.9% | $968,879 |
| 🟢 | PF_SUPERUSD | -159.6% | $2,844,629 |
| 🟢 | PF_RIVERUSD | +113.9% | $1,422,629 |
| 🟢 | PF_CATIUSD | -49.3% | $3,886,095 |
| 🟢 | PF_BATUSD | -32.5% | $2,686,014 |
| ⚪ | PF_NEARUSD | +25.9% | $2,264,798 |
| ⚪ | PF_XTZUSD | -15.1% | $1,478,964 |
| ⚪ | PF_LDOUSD | -14.5% | $1,979,554 |

_🟢 = crowd paying >30%/yr to hold a side. Historically mean-reverting; also a froth gauge. Rate math is approximate._

## 2. Cross-exchange basis (US venues)
- ⚪ **BTC** gap **0.094%** (gemini → coinbase) — coinbase: $49,799.67, kraken: $49,783.40, gemini: $49,752.88
- 🟢 **ETH** gap **0.333%** (gemini → kraken) — coinbase: $1,589.95, kraken: $1,590.12, gemini: $1,584.85

_Gaps under ~0.3% are normal noise/fees. Persistent large gaps usually mean withdrawal friction somewhere — information either way._

## 3. Small-coin radar (ranks ~250-500, whale-free zone)
| Coin | Rank | Mcap | 24h vol/mcap | 24h move |
|---|---|---|---|---|
| Catizen (CATI) | #455 | $36.9M | 0.62x | +31.4% |
| ETHGas (GWEI) | #478 | $34.3M | 0.52x | +29.3% |

_⚠️ WATCHLIST ONLY. Volume spikes in small coins are often pumps, listings, or news. Research before touching; never a buy signal by itself._

## 4. Volatility regime (feeds your momentum bot)
- 🟡 **BTC: MIXED** — efficiency ratio 0.25, realized vol 10d 55% vs 60d 69%
- 🟡 **ETH: MIXED** — efficiency ratio 0.32, realized vol 10d 59% vs 60d 70%

_TRENDING = momentum strategies feed well. CHOPPY = expect your momentum bot to sit in cash a lot (correct behavior)._

## 5. Stablecoin pegs (mechanical stress gauge)
- ⚪ **FDUSD** $0.9976 (-0.24% vs peg)
- ⚪ **USDT** $0.9996 (-0.04% vs peg)
- ⚪ **USDC** $0.9997 (-0.03% vs peg)
- ⚪ **USDe** $0.9998 (-0.02% vs peg)
- ⚪ **PYUSD** $0.9999 (-0.01% vs peg)
- ⚪ **DAI** $0.9999 (-0.01% vs peg)

_Flags at ±0.3%. Small persistent discounts = redemption friction; large = panic. Tail risk on depegs is total loss - observation, not a trade._

## 6. Volatility spike (dislocation weather siren)
- ⚪ **BTC** 24h vol 58% vs 30d norm 78% (0.7x)
- ⚪ **ETH** 24h vol 57% vs 30d norm 81% (0.7x)

_>2x = markets dislocating; spreads widen and forced flows appear. Expect the momentum bot and basis gaps to behave unusually._

## 7. Funding persistence (days each perp has stayed crowded)
| Perp | Days crowded | Funding now | Worst seen |
|---|---|---|---|
| PF_SOLUSD | 2 | -783.9% | 783.9% |
| PF_RIVERUSD | 2 | +113.9% | 177.9% |
| PF_SUPERUSD | 1 | -159.6% | 159.6% |
| PF_CATIUSD | 1 | -49.3% | 49.3% |
| PF_BATUSD | 1 | -32.5% | 32.5% |

**Resolved since last scan:** PF_RAYUSD (crowded 2d, worst 186%), PF_NEARUSD (crowded 4d, worst 152%), PF_MOVRUSD (crowded 3d, worst 380%)

_Persistence separates blips from durable structural payments - the raw evidence file for the funding-harvest hypothesis._

---
_All data from free public endpoints (Kraken, Coinbase, Gemini, CoinGecko). Nothing here is financial advice; flags are conditions to research, not trades to take._
