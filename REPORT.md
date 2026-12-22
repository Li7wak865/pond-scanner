# Pond Scanner Report
**Scan time:** 2026-12-22 14:03 UTC

**Flags this scan:** 8 

## 1. Funding skew (crowded positioning)
| | Perp | Annualized funding | 24h vol |
|---|---|---|---|
| 🟢 | PF_SOLUSD | -365.1% | $897,510 |
| 🟢 | PF_MOVRUSD | +196.8% | $1,707,393 |
| 🟢 | PF_RIVERUSD | +81.4% | $2,419,872 |
| 🟢 | PF_RAYUSD | -44.4% | $613,915 |
| 🟢 | PF_UNIUSD | -44.3% | $511,818 |
| 🟢 | PF_NEARUSD | +43.6% | $2,654,378 |
| ⚪ | PF_WLDUSD | -20.7% | $7,109,028 |
| ⚪ | PF_ZROUSD | +17.5% | $521,859 |

_🟢 = crowd paying >30%/yr to hold a side. Historically mean-reverting; also a froth gauge. Rate math is approximate._

## 2. Cross-exchange basis (US venues)
- ⚪ **BTC** gap **0.043%** (gemini → coinbase) — coinbase: $45,264.11, kraken: $45,258.60, gemini: $45,244.66
- ⚪ **ETH** gap **0.071%** (kraken → gemini) — coinbase: $1,472.06, kraken: $1,471.96, gemini: $1,473.00

_Gaps under ~0.3% are normal noise/fees. Persistent large gaps usually mean withdrawal friction somewhere — information either way._

## 3. Small-coin radar (ranks ~250-500, whale-free zone)
| Coin | Rank | Mcap | 24h vol/mcap | 24h move |
|---|---|---|---|---|
| o1.exchange (O) | #418 | $40.5M | 1.46x | -30.1% |
| Semicon Bull 3X ETF (bStocks Tokenized ETF) (SOXLB) | #413 | $41.5M | 1.27x | -15.9% |

_⚠️ WATCHLIST ONLY. Volume spikes in small coins are often pumps, listings, or news. Research before touching; never a buy signal by itself._

## 4. Volatility regime (feeds your momentum bot)
- 🟢 **BTC: TRENDING** — efficiency ratio 0.37, realized vol 10d 43% vs 60d 65%
- 🔴 **ETH: CHOPPY** — efficiency ratio 0.17, realized vol 10d 67% vs 60d 69%

_TRENDING = momentum strategies feed well. CHOPPY = expect your momentum bot to sit in cash a lot (correct behavior)._

## 5. Stablecoin pegs (mechanical stress gauge)
- ⚪ **FDUSD** $0.9973 (-0.27% vs peg)
- ⚪ **USDe** $0.9992 (-0.08% vs peg)
- ⚪ **USDT** $0.9992 (-0.08% vs peg)
- ⚪ **USDC** $0.9997 (-0.03% vs peg)
- ⚪ **PYUSD** $0.9999 (-0.01% vs peg)
- ⚪ **DAI** $1.0000 (+0.00% vs peg)

_Flags at ±0.3%. Small persistent discounts = redemption friction; large = panic. Tail risk on depegs is total loss - observation, not a trade._

## 6. Volatility spike (dislocation weather siren)
- ⚪ **BTC** 24h vol 57% vs 30d norm 78% (0.7x)
- ⚪ **ETH** 24h vol 67% vs 30d norm 82% (0.8x)

_>2x = markets dislocating; spreads widen and forced flows appear. Expect the momentum bot and basis gaps to behave unusually._

## 7. Funding persistence (days each perp has stayed crowded)
| Perp | Days crowded | Funding now | Worst seen |
|---|---|---|---|
| PF_MOVRUSD | 4 | +196.8% | 264.4% |
| PF_UNIUSD | 2 | -44.3% | 112.3% |
| PF_SOLUSD | 1 | -365.1% | 365.1% |
| PF_RIVERUSD | 1 | +81.4% | 91.7% |
| PF_RAYUSD | 1 | -44.4% | 44.4% |
| PF_NEARUSD | 1 | +43.6% | 43.6% |

**Resolved since last scan:** PF_TRUMPUSD (crowded 2d, worst 108%)

_Persistence separates blips from durable structural payments - the raw evidence file for the funding-harvest hypothesis._

---
_All data from free public endpoints (Kraken, Coinbase, Gemini, CoinGecko). Nothing here is financial advice; flags are conditions to research, not trades to take._
