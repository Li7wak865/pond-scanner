# Pond Scanner Report
**Scan time:** 2026-12-24 22:56 UTC

**Flags this scan:** 9 

## 1. Funding skew (crowded positioning)
| | Perp | Annualized funding | 24h vol |
|---|---|---|---|
| 🟢 | PF_SOLUSD | +347.1% | $773,989 |
| 🟢 | PF_MOVRUSD | +248.2% | $883,926 |
| 🟢 | PF_RAYUSD | -186.2% | $515,341 |
| 🟢 | PF_NEARUSD | -108.7% | $1,804,941 |
| 🟢 | PF_RIVERUSD | +86.9% | $1,904,109 |
| 🟢 | PF_CROUSD | -58.4% | $948,980 |
| ⚪ | PF_FILUSD | -19.4% | $2,819,829 |
| ⚪ | PF_VIRTUALUSD | +18.7% | $1,744,612 |

_🟢 = crowd paying >30%/yr to hold a side. Historically mean-reverting; also a froth gauge. Rate math is approximate._

## 2. Cross-exchange basis (US venues)
- ⚪ **BTC** gap **0.010%** (coinbase → gemini) — coinbase: $49,078.02, kraken: $49,080.10, gemini: $49,082.71
- ⚪ **ETH** gap **0.072%** (coinbase → gemini) — coinbase: $1,558.87, kraken: $1,558.96, gemini: $1,560.00

_Gaps under ~0.3% are normal noise/fees. Persistent large gaps usually mean withdrawal friction somewhere — information either way._

## 3. Small-coin radar (ranks ~250-500, whale-free zone)
| Coin | Rank | Mcap | 24h vol/mcap | 24h move |
|---|---|---|---|---|
| MetaDAO (META) | #340 | $58.4M | 1.43x | +40.6% |
| GALA (GALA) | #358 | $52.4M | 0.92x | +22.0% |
| SkyAI (SKYAI) | #276 | $76.0M | 0.65x | -28.8% |

_⚠️ WATCHLIST ONLY. Volume spikes in small coins are often pumps, listings, or news. Research before touching; never a buy signal by itself._

## 4. Volatility regime (feeds your momentum bot)
- 🔴 **BTC: CHOPPY** — efficiency ratio 0.13, realized vol 10d 60% vs 60d 69%
- 🔴 **ETH: CHOPPY** — efficiency ratio 0.17, realized vol 10d 59% vs 60d 70%

_TRENDING = momentum strategies feed well. CHOPPY = expect your momentum bot to sit in cash a lot (correct behavior)._

## 5. Stablecoin pegs (mechanical stress gauge)
- ⚪ **FDUSD** $0.9972 (-0.28% vs peg)
- ⚪ **USDT** $0.9995 (-0.05% vs peg)
- ⚪ **USDe** $0.9997 (-0.03% vs peg)
- ⚪ **USDC** $0.9998 (-0.02% vs peg)
- ⚪ **PYUSD** $1.0000 (-0.00% vs peg)
- ⚪ **DAI** $1.0000 (-0.00% vs peg)

_Flags at ±0.3%. Small persistent discounts = redemption friction; large = panic. Tail risk on depegs is total loss - observation, not a trade._

## 6. Volatility spike (dislocation weather siren)
- ⚪ **BTC** 24h vol 57% vs 30d norm 78% (0.7x)
- ⚪ **ETH** 24h vol 55% vs 30d norm 81% (0.7x)

_>2x = markets dislocating; spreads widen and forced flows appear. Expect the momentum bot and basis gaps to behave unusually._

## 7. Funding persistence (days each perp has stayed crowded)
| Perp | Days crowded | Funding now | Worst seen |
|---|---|---|---|
| PF_NEARUSD | 3 | -108.7% | 132.4% |
| PF_MOVRUSD | 2 | +248.2% | 379.6% |
| PF_SOLUSD | 1 | +347.1% | 347.1% |
| PF_RAYUSD | 1 | -186.2% | 186.2% |
| PF_RIVERUSD | 1 | +86.9% | 177.9% |
| PF_CROUSD | 1 | -58.4% | 58.4% |

**Resolved since last scan:** PF_UNIUSD (crowded 1d, worst 54%), PF_ZIGUSD (crowded 2d, worst 47%)

_Persistence separates blips from durable structural payments - the raw evidence file for the funding-harvest hypothesis._

---
_All data from free public endpoints (Kraken, Coinbase, Gemini, CoinGecko). Nothing here is financial advice; flags are conditions to research, not trades to take._
