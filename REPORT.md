# Pond Scanner Report
**Scan time:** 2026-12-29 19:58 UTC

**Flags this scan:** 5 

## 1. Funding skew (crowded positioning)
| | Perp | Annualized funding | 24h vol |
|---|---|---|---|
| 🟢 | PF_RIVERUSD | +197.1% | $4,598,494 |
| 🟢 | PF_NEARUSD | +53.2% | $3,011,793 |
| ⚪ | PF_ETHFIUSD | -24.3% | $551,477 |
| ⚪ | PF_MOVRUSD | +24.2% | $1,260,384 |
| ⚪ | PF_TRUMPUSD | +21.6% | $1,028,354 |
| ⚪ | PF_RAYUSD | +20.3% | $604,067 |
| ⚪ | PF_UNIUSD | +16.4% | $907,636 |
| ⚪ | PF_WLDUSD | -12.8% | $3,487,534 |

_🟢 = crowd paying >30%/yr to hold a side. Historically mean-reverting; also a froth gauge. Rate math is approximate._

## 2. Cross-exchange basis (US venues)
- ⚪ **BTC** gap **0.080%** (gemini → kraken) — coinbase: $47,781.47, kraken: $47,788.70, gemini: $47,750.54
- ⚪ **ETH** gap **0.044%** (gemini → kraken) — coinbase: $1,529.53, kraken: $1,529.84, gemini: $1,529.17

_Gaps under ~0.3% are normal noise/fees. Persistent large gaps usually mean withdrawal friction somewhere — information either way._

## 3. Small-coin radar (ranks ~250-500, whale-free zone)
| Coin | Rank | Mcap | 24h vol/mcap | 24h move |
|---|---|---|---|---|
| Clovis Network (CLO) | #479 | $33.4M | 1.28x | +98.5% |
| Frax (prev. FXS) (FRAX) | #459 | $35.8M | 0.76x | -40.1% |

_⚠️ WATCHLIST ONLY. Volume spikes in small coins are often pumps, listings, or news. Research before touching; never a buy signal by itself._

## 4. Volatility regime (feeds your momentum bot)
- 🔴 **BTC: CHOPPY** — efficiency ratio 0.12, realized vol 10d 57% vs 60d 69%
- 🔴 **ETH: CHOPPY** — efficiency ratio 0.03, realized vol 10d 42% vs 60d 70%

_TRENDING = momentum strategies feed well. CHOPPY = expect your momentum bot to sit in cash a lot (correct behavior)._

## 5. Stablecoin pegs (mechanical stress gauge)
- 🟢 **FDUSD** $0.9965 (-0.35% vs peg)
- ⚪ **USDT** $0.9992 (-0.08% vs peg)
- ⚪ **USDe** $0.9994 (-0.06% vs peg)
- ⚪ **USDC** $0.9997 (-0.03% vs peg)
- ⚪ **DAI** $1.0000 (+0.00% vs peg)
- ⚪ **PYUSD** $1.0000 (+0.00% vs peg)

_Flags at ±0.3%. Small persistent discounts = redemption friction; large = panic. Tail risk on depegs is total loss - observation, not a trade._

## 6. Volatility spike (dislocation weather siren)
- ⚪ **BTC** 24h vol 31% vs 30d norm 77% (0.4x)
- ⚪ **ETH** 24h vol 38% vs 30d norm 80% (0.5x)

_>2x = markets dislocating; spreads widen and forced flows appear. Expect the momentum bot and basis gaps to behave unusually._

## 7. Funding persistence (days each perp has stayed crowded)
| Perp | Days crowded | Funding now | Worst seen |
|---|---|---|---|
| PF_RIVERUSD | 3 | +197.1% | 197.1% |
| PF_NEARUSD | 1 | +53.2% | 87.9% |

**Resolved since last scan:** PF_MOVRUSD (crowded 4d, worst 309%), PF_RENDERUSD (crowded 1d, worst 35%)

_Persistence separates blips from durable structural payments - the raw evidence file for the funding-harvest hypothesis._

---
_All data from free public endpoints (Kraken, Coinbase, Gemini, CoinGecko). Nothing here is financial advice; flags are conditions to research, not trades to take._
