# Pond Scanner Report
**Scan time:** 2026-12-20 12:19 UTC

**Flags this scan:** 7 

## 1. Funding skew (crowded positioning)
| | Perp | Annualized funding | 24h vol |
|---|---|---|---|
| 🟢 | PF_MOVRUSD | +161.5% | $691,003 |
| 🟢 | PF_NEARUSD | +73.1% | $1,615,537 |
| 🟢 | PF_MNTUSD | -38.6% | $1,167,133 |
| 🟢 | PF_TRUMPUSD | -31.0% | $666,246 |
| 🟢 | PF_PONSUSD | -30.2% | $5,175,746 |
| ⚪ | PF_ZROUSD | -18.5% | $859,188 |
| ⚪ | PF_FILUSD | -13.3% | $1,136,443 |
| ⚪ | PF_RIVERUSD | -12.7% | $2,180,431 |

_🟢 = crowd paying >30%/yr to hold a side. Historically mean-reverting; also a froth gauge. Rate math is approximate._

## 2. Cross-exchange basis (US venues)
- ⚪ **BTC** gap **0.004%** (kraken → coinbase) — coinbase: $46,434.26, kraken: $46,432.40, gemini: $46,434.00
- ⚪ **ETH** gap **0.061%** (kraken → gemini) — coinbase: $1,550.63, kraken: $1,550.28, gemini: $1,551.22

_Gaps under ~0.3% are normal noise/fees. Persistent large gaps usually mean withdrawal friction somewhere — information either way._

## 3. Small-coin radar (ranks ~250-500, whale-free zone)
| Coin | Rank | Mcap | 24h vol/mcap | 24h move |
|---|---|---|---|---|
| o1.exchange (O) | #282 | $76.5M | 1.61x | -23.5% |
| Lombard (BARD) | #428 | $40.5M | 0.87x | +16.2% |

_⚠️ WATCHLIST ONLY. Volume spikes in small coins are often pumps, listings, or news. Research before touching; never a buy signal by itself._

## 4. Volatility regime (feeds your momentum bot)
- 🟢 **BTC: TRENDING** — efficiency ratio 0.36, realized vol 10d 41% vs 60d 65%
- 🔴 **ETH: CHOPPY** — efficiency ratio 0.12, realized vol 10d 62% vs 60d 69%

_TRENDING = momentum strategies feed well. CHOPPY = expect your momentum bot to sit in cash a lot (correct behavior)._

## 5. Stablecoin pegs (mechanical stress gauge)
- ⚪ **FDUSD** $0.9977 (-0.23% vs peg)
- ⚪ **USDT** $0.9995 (-0.05% vs peg)
- ⚪ **USDe** $0.9997 (-0.03% vs peg)
- ⚪ **USDC** $0.9997 (-0.03% vs peg)
- ⚪ **DAI** $1.0000 (+0.00% vs peg)
- ⚪ **PYUSD** $1.0000 (+0.00% vs peg)

_Flags at ±0.3%. Small persistent discounts = redemption friction; large = panic. Tail risk on depegs is total loss - observation, not a trade._

## 6. Volatility spike (dislocation weather siren)
- ⚪ **BTC** 24h vol 25% vs 30d norm 81% (0.3x)
- ⚪ **ETH** 24h vol 34% vs 30d norm 86% (0.4x)

_>2x = markets dislocating; spreads widen and forced flows appear. Expect the momentum bot and basis gaps to behave unusually._

## 7. Funding persistence (days each perp has stayed crowded)
| Perp | Days crowded | Funding now | Worst seen |
|---|---|---|---|
| PF_MOVRUSD | 2 | +161.5% | 258.9% |
| PF_NEARUSD | 1 | +73.1% | 73.1% |
| PF_MNTUSD | 1 | -38.6% | 38.6% |
| PF_TRUMPUSD | 1 | -31.0% | 31.0% |
| PF_PONSUSD | 1 | -30.2% | 30.2% |

**Resolved since last scan:** PF_UNIUSD (crowded 1d, worst 99%), PF_RIVERUSD (crowded 2d, worst 89%)

_Persistence separates blips from durable structural payments - the raw evidence file for the funding-harvest hypothesis._

---
_All data from free public endpoints (Kraken, Coinbase, Gemini, CoinGecko). Nothing here is financial advice; flags are conditions to research, not trades to take._
