# Pond Scanner Report
**Scan time:** 2027-01-01 06:57 UTC

**Flags this scan:** 6 

## 1. Funding skew (crowded positioning)
| | Perp | Annualized funding | 24h vol |
|---|---|---|---|
| 🟢 | PF_SOLUSD | +127.6% | $1,194,900 |
| 🟢 | PF_RIVERUSD | +66.7% | $3,238,621 |
| ⚪ | PF_GRASSUSD | -29.1% | $985,010 |
| ⚪ | PF_NEARUSD | +22.3% | $3,845,730 |
| ⚪ | PF_VIRTUALUSD | -14.8% | $1,038,026 |
| ⚪ | PF_ZROUSD | +12.1% | $532,667 |
| ⚪ | PF_WLDUSD | -10.1% | $4,841,900 |
| ⚪ | PF_PONSUSD | +8.2% | $1,890,513 |

_🟢 = crowd paying >30%/yr to hold a side. Historically mean-reverting; also a froth gauge. Rate math is approximate._

## 2. Cross-exchange basis (US venues)
- ⚪ **BTC** gap **0.030%** (kraken → gemini) — coinbase: $49,311.26, kraken: $49,299.90, gemini: $49,314.48
- 🟢 **ETH** gap **0.446%** (gemini → coinbase) — coinbase: $1,600.55, kraken: $1,600.54, gemini: $1,593.45

_Gaps under ~0.3% are normal noise/fees. Persistent large gaps usually mean withdrawal friction somewhere — information either way._

## 3. Small-coin radar (ranks ~250-500, whale-free zone)
| Coin | Rank | Mcap | 24h vol/mcap | 24h move |
|---|---|---|---|---|
| Enjin Coin (ENJ) | #438 | $38.1M | 1.60x | -22.0% |
| Ritual (RITUAL) | #346 | $54.7M | 0.54x | +20.1% |

_⚠️ WATCHLIST ONLY. Volume spikes in small coins are often pumps, listings, or news. Research before touching; never a buy signal by itself._

## 4. Volatility regime (feeds your momentum bot)
- 🔴 **BTC: CHOPPY** — efficiency ratio 0.09, realized vol 10d 42% vs 60d 69%
- 🟡 **ETH: MIXED** — efficiency ratio 0.22, realized vol 10d 33% vs 60d 70%

_TRENDING = momentum strategies feed well. CHOPPY = expect your momentum bot to sit in cash a lot (correct behavior)._

## 5. Stablecoin pegs (mechanical stress gauge)
- 🟢 **FDUSD** $0.9949 (-0.51% vs peg)
- ⚪ **USDT** $0.9991 (-0.09% vs peg)
- ⚪ **USDe** $0.9992 (-0.08% vs peg)
- ⚪ **USDC** $0.9997 (-0.03% vs peg)
- ⚪ **PYUSD** $1.0000 (-0.00% vs peg)
- ⚪ **DAI** $1.0000 (+0.00% vs peg)

_Flags at ±0.3%. Small persistent discounts = redemption friction; large = panic. Tail risk on depegs is total loss - observation, not a trade._

## 6. Volatility spike (dislocation weather siren)
- ⚪ **BTC** 24h vol 51% vs 30d norm 77% (0.7x)
- ⚪ **ETH** 24h vol 52% vs 30d norm 80% (0.7x)

_>2x = markets dislocating; spreads widen and forced flows appear. Expect the momentum bot and basis gaps to behave unusually._

## 7. Funding persistence (days each perp has stayed crowded)
| Perp | Days crowded | Funding now | Worst seen |
|---|---|---|---|
| PF_RIVERUSD | 6 | +66.7% | 250.4% |
| PF_SOLUSD | 3 | +127.6% | 965.1% |

**Resolved since last scan:** PF_RAYUSD (crowded 2d, worst 179%), PF_NEARUSD (crowded 2d, worst 53%), PF_RENDERUSD (crowded 2d, worst 35%)

_Persistence separates blips from durable structural payments - the raw evidence file for the funding-harvest hypothesis._

---
_All data from free public endpoints (Kraken, Coinbase, Gemini, CoinGecko). Nothing here is financial advice; flags are conditions to research, not trades to take._
