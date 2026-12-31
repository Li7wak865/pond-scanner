# Pond Scanner Report
**Scan time:** 2026-12-31 06:24 UTC

**Flags this scan:** 13 

## 1. Funding skew (crowded positioning)
| | Perp | Annualized funding | 24h vol |
|---|---|---|---|
| 🟢 | PF_MOVRUSD | +414.9% | $1,533,505 |
| 🟢 | PF_RIVERUSD | +250.4% | $2,836,023 |
| 🟢 | PF_SOLUSD | +109.7% | $747,476 |
| 🟢 | PF_ZROUSD | +44.6% | $698,438 |
| 🟢 | PF_UNIUSD | +42.1% | $1,116,192 |
| 🟢 | PF_SUPERUSD | -35.4% | $2,292,662 |
| 🟢 | PF_TRUMPUSD | +33.9% | $801,278 |
| ⚪ | PF_GRASSUSD | -24.6% | $1,157,130 |

_🟢 = crowd paying >30%/yr to hold a side. Historically mean-reverting; also a froth gauge. Rate math is approximate._

## 2. Cross-exchange basis (US venues)
- ⚪ **BTC** gap **0.036%** (coinbase → kraken) — coinbase: $51,143.07, kraken: $51,161.70, gemini: $51,144.01
- ⚪ **ETH** gap **0.146%** (gemini → kraken) — coinbase: $1,648.41, kraken: $1,648.75, gemini: $1,646.35

_Gaps under ~0.3% are normal noise/fees. Persistent large gaps usually mean withdrawal friction somewhere — information either way._

## 3. Small-coin radar (ranks ~250-500, whale-free zone)
| Coin | Rank | Mcap | 24h vol/mcap | 24h move |
|---|---|---|---|---|
| Enjin Coin (ENJ) | #357 | $53.0M | 3.05x | +72.5% |
| RedStone (RED) | #297 | $71.1M | 2.32x | +44.3% |
| HOME (HOME) | #358 | $54.2M | 1.54x | -24.0% |
| Acurast (ACU) | #373 | $50.4M | 0.98x | +22.2% |
| Impossible Cloud Network Token (ICNT) | #305 | $69.1M | 0.55x | -20.5% |

_⚠️ WATCHLIST ONLY. Volume spikes in small coins are often pumps, listings, or news. Research before touching; never a buy signal by itself._

## 4. Volatility regime (feeds your momentum bot)
- 🔴 **BTC: CHOPPY** — efficiency ratio 0.20, realized vol 10d 54% vs 60d 70%
- 🟡 **ETH: MIXED** — efficiency ratio 0.28, realized vol 10d 41% vs 60d 71%

_TRENDING = momentum strategies feed well. CHOPPY = expect your momentum bot to sit in cash a lot (correct behavior)._

## 5. Stablecoin pegs (mechanical stress gauge)
- 🟢 **FDUSD** $0.9968 (-0.32% vs peg)
- ⚪ **USDT** $0.9991 (-0.09% vs peg)
- ⚪ **USDC** $0.9996 (-0.04% vs peg)
- ⚪ **USDe** $0.9996 (-0.04% vs peg)
- ⚪ **DAI** $1.0000 (+0.00% vs peg)
- ⚪ **PYUSD** $1.0000 (+0.00% vs peg)

_Flags at ±0.3%. Small persistent discounts = redemption friction; large = panic. Tail risk on depegs is total loss - observation, not a trade._

## 6. Volatility spike (dislocation weather siren)
- ⚪ **BTC** 24h vol 61% vs 30d norm 77% (0.8x)
- ⚪ **ETH** 24h vol 58% vs 30d norm 79% (0.7x)

_>2x = markets dislocating; spreads widen and forced flows appear. Expect the momentum bot and basis gaps to behave unusually._

## 7. Funding persistence (days each perp has stayed crowded)
| Perp | Days crowded | Funding now | Worst seen |
|---|---|---|---|
| PF_RIVERUSD | 5 | +250.4% | 250.4% |
| PF_MOVRUSD | 2 | +414.9% | 414.9% |
| PF_SOLUSD | 2 | +109.7% | 965.1% |
| PF_TRUMPUSD | 2 | +33.9% | 34.9% |
| PF_ZROUSD | 1 | +44.6% | 44.6% |
| PF_UNIUSD | 1 | +42.1% | 42.1% |
| PF_SUPERUSD | 1 | -35.4% | 35.4% |

**Resolved since last scan:** PF_NEARUSD (crowded 3d, worst 134%)

_Persistence separates blips from durable structural payments - the raw evidence file for the funding-harvest hypothesis._

---
_All data from free public endpoints (Kraken, Coinbase, Gemini, CoinGecko). Nothing here is financial advice; flags are conditions to research, not trades to take._
