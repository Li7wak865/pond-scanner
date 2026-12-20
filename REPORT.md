# Pond Scanner Report
**Scan time:** 2026-12-20 21:37 UTC

**Flags this scan:** 4 

## 1. Funding skew (crowded positioning)
| | Perp | Annualized funding | 24h vol |
|---|---|---|---|
| 🟢 | PF_SOLUSD | -272.3% | $602,009 |
| 🟢 | PF_MOVRUSD | +264.4% | $1,308,031 |
| 🟢 | PF_ONDOUSD | -32.5% | $8,429,142 |
| ⚪ | PF_VIRTUALUSD | -21.0% | $1,458,550 |
| ⚪ | PF_NEARUSD | -18.3% | $1,587,886 |
| ⚪ | PF_APTUSD | -18.1% | $576,532 |
| ⚪ | PF_SUIUSD | -18.1% | $8,389,882 |
| ⚪ | PF_RIVERUSD | -12.7% | $1,854,555 |

_🟢 = crowd paying >30%/yr to hold a side. Historically mean-reverting; also a froth gauge. Rate math is approximate._

## 2. Cross-exchange basis (US venues)
- ⚪ **BTC** gap **0.121%** (gemini → kraken) — coinbase: $46,277.36, kraken: $46,325.80, gemini: $46,270.01
- ⚪ **ETH** gap **0.243%** (gemini → kraken) — coinbase: $1,531.55, kraken: $1,534.28, gemini: $1,530.56

_Gaps under ~0.3% are normal noise/fees. Persistent large gaps usually mean withdrawal friction somewhere — information either way._

## 3. Small-coin radar (ranks ~250-500, whale-free zone)
| Coin | Rank | Mcap | 24h vol/mcap | 24h move |
|---|---|---|---|---|
| o1.exchange (O) | #303 | $69.0M | 0.75x | -22.7% |

_⚠️ WATCHLIST ONLY. Volume spikes in small coins are often pumps, listings, or news. Research before touching; never a buy signal by itself._

## 4. Volatility regime (feeds your momentum bot)
- 🟢 **BTC: TRENDING** — efficiency ratio 0.37, realized vol 10d 41% vs 60d 65%
- 🔴 **ETH: CHOPPY** — efficiency ratio 0.14, realized vol 10d 64% vs 60d 69%

_TRENDING = momentum strategies feed well. CHOPPY = expect your momentum bot to sit in cash a lot (correct behavior)._

## 5. Stablecoin pegs (mechanical stress gauge)
- ⚪ **FDUSD** $0.9982 (-0.18% vs peg)
- ⚪ **USDT** $0.9996 (-0.04% vs peg)
- ⚪ **USDC** $0.9998 (-0.02% vs peg)
- ⚪ **USDe** $0.9998 (-0.02% vs peg)
- ⚪ **DAI** $1.0000 (+0.00% vs peg)
- ⚪ **PYUSD** $1.0000 (+0.00% vs peg)

_Flags at ±0.3%. Small persistent discounts = redemption friction; large = panic. Tail risk on depegs is total loss - observation, not a trade._

## 6. Volatility spike (dislocation weather siren)
- ⚪ **BTC** 24h vol 54% vs 30d norm 81% (0.7x)
- ⚪ **ETH** 24h vol 61% vs 30d norm 84% (0.7x)

_>2x = markets dislocating; spreads widen and forced flows appear. Expect the momentum bot and basis gaps to behave unusually._

## 7. Funding persistence (days each perp has stayed crowded)
| Perp | Days crowded | Funding now | Worst seen |
|---|---|---|---|
| PF_MOVRUSD | 2 | +264.4% | 264.4% |
| PF_SOLUSD | 1 | -272.3% | 272.3% |
| PF_ONDOUSD | 1 | -32.5% | 32.5% |

**Resolved since last scan:** PF_NEARUSD (crowded 1d, worst 73%), PF_MNTUSD (crowded 1d, worst 39%), PF_TRUMPUSD (crowded 1d, worst 31%), PF_PONSUSD (crowded 1d, worst 30%)

_Persistence separates blips from durable structural payments - the raw evidence file for the funding-harvest hypothesis._

---
_All data from free public endpoints (Kraken, Coinbase, Gemini, CoinGecko). Nothing here is financial advice; flags are conditions to research, not trades to take._
