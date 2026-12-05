# Pond Scanner Report
**Scan time:** 2026-12-05 07:49 UTC

**Flags this scan:** 16 

## 1. Funding skew (crowded positioning)
| | Perp | Annualized funding | 24h vol |
|---|---|---|---|
| 🟢 | PF_RAYUSD | -360.2% | $817,456 |
| 🟢 | PF_LINKUSD | -253.7% | $668,631 |
| 🟢 | PF_RIVERUSD | -200.1% | $4,772,866 |
| 🟢 | PF_SOLUSD | -182.4% | $2,083,224 |
| 🟢 | PF_ICPUSD | -149.3% | $1,193,323 |
| 🟢 | PF_RUNEUSD | -144.0% | $589,190 |
| 🟢 | PF_NEARUSD | -117.0% | $4,858,634 |
| 🟢 | PF_ATOMUSD | -83.8% | $557,640 |

_🟢 = crowd paying >30%/yr to hold a side. Historically mean-reverting; also a froth gauge. Rate math is approximate._

## 2. Cross-exchange basis (US venues)
- ⚪ **BTC** gap **0.038%** (kraken → gemini) — coinbase: $44,680.82, kraken: $44,673.30, gemini: $44,690.40
- ⚪ **ETH** gap **0.095%** (kraken → gemini) — coinbase: $1,405.60, kraken: $1,405.54, gemini: $1,406.87

_Gaps under ~0.3% are normal noise/fees. Persistent large gaps usually mean withdrawal friction somewhere — information either way._

## 3. Small-coin radar (ranks ~250-500, whale-free zone)
| Coin | Rank | Mcap | 24h vol/mcap | 24h move |
|---|---|---|---|---|
| ApeCoin (APE) | #446 | $36.3M | 0.98x | -27.6% |
| Nervos Network (CKB) | #346 | $53.9M | 0.64x | +23.1% |
| WINkLink (WIN) | #430 | $37.9M | 0.52x | -15.7% |

_⚠️ WATCHLIST ONLY. Volume spikes in small coins are often pumps, listings, or news. Research before touching; never a buy signal by itself._

## 4. Volatility regime (feeds your momentum bot)
- 🟢 **BTC: TRENDING** — efficiency ratio 0.72, realized vol 10d 91% vs 60d 55%
- 🟢 **ETH: TRENDING** — efficiency ratio 0.61, realized vol 10d 69% vs 60d 58%

_TRENDING = momentum strategies feed well. CHOPPY = expect your momentum bot to sit in cash a lot (correct behavior)._

## 5. Stablecoin pegs (mechanical stress gauge)
- 🟢 **FDUSD** $0.9920 (-0.80% vs peg)
- ⚪ **USDe** $0.9986 (-0.14% vs peg)
- ⚪ **USDT** $0.9988 (-0.12% vs peg)
- ⚪ **USDC** $0.9993 (-0.07% vs peg)
- ⚪ **PYUSD** $1.0000 (-0.00% vs peg)
- ⚪ **DAI** $1.0000 (+0.00% vs peg)

_Flags at ±0.3%. Small persistent discounts = redemption friction; large = panic. Tail risk on depegs is total loss - observation, not a trade._

## 6. Volatility spike (dislocation weather siren)
- ⚪ **BTC** 24h vol 135% vs 30d norm 71% (1.9x)
- ⚪ **ETH** 24h vol 145% vs 30d norm 79% (1.8x)

_>2x = markets dislocating; spreads widen and forced flows appear. Expect the momentum bot and basis gaps to behave unusually._

## 7. Funding persistence (days each perp has stayed crowded)
| Perp | Days crowded | Funding now | Worst seen |
|---|---|---|---|
| PF_RAYUSD | 3 | -360.2% | 360.2% |
| PF_RIVERUSD | 2 | -200.1% | 200.1% |
| PF_ICPUSD | 2 | -149.3% | 149.3% |
| PF_UNIUSD | 2 | +43.2% | 95.8% |
| PF_LINKUSD | 1 | -253.7% | 253.7% |
| PF_SOLUSD | 1 | -182.4% | 182.4% |
| PF_RUNEUSD | 1 | -144.0% | 144.0% |
| PF_NEARUSD | 1 | -117.0% | 117.0% |
| PF_ATOMUSD | 1 | -83.8% | 83.8% |
| PF_AVAXUSD | 1 | -75.3% | 75.3% |
| PF_ZROUSD | 1 | -38.3% | 38.3% |
| PF_SUIUSD | 1 | -37.4% | 37.4% |

_Persistence separates blips from durable structural payments - the raw evidence file for the funding-harvest hypothesis._

---
_All data from free public endpoints (Kraken, Coinbase, Gemini, CoinGecko). Nothing here is financial advice; flags are conditions to research, not trades to take._
