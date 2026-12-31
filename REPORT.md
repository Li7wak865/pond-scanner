# Pond Scanner Report
**Scan time:** 2026-12-31 19:52 UTC

**Flags this scan:** 10 

## 1. Funding skew (crowded positioning)
| | Perp | Annualized funding | 24h vol |
|---|---|---|---|
| 🟢 | PF_SOLUSD | -782.7% | $1,445,309 |
| 🟢 | PF_RAYUSD | -179.3% | $514,224 |
| 🟢 | PF_RIVERUSD | -150.8% | $3,742,588 |
| 🟢 | PF_NEARUSD | -52.7% | $5,173,685 |
| 🟢 | PF_RENDERUSD | +34.5% | $594,087 |
| ⚪ | PF_ZROUSD | +21.0% | $521,405 |
| ⚪ | PF_VIRTUALUSD | -19.4% | $1,060,110 |
| ⚪ | PF_DOTUSD | -14.3% | $12,964,555 |

_🟢 = crowd paying >30%/yr to hold a side. Historically mean-reverting; also a froth gauge. Rate math is approximate._

## 2. Cross-exchange basis (US venues)
- ⚪ **BTC** gap **0.280%** (gemini → kraken) — coinbase: $49,277.48, kraken: $49,287.40, gemini: $49,150.00
- ⚪ **ETH** gap **0.110%** (gemini → kraken) — coinbase: $1,588.13, kraken: $1,588.38, gemini: $1,586.64

_Gaps under ~0.3% are normal noise/fees. Persistent large gaps usually mean withdrawal friction somewhere — information either way._

## 3. Small-coin radar (ranks ~250-500, whale-free zone)
| Coin | Rank | Mcap | 24h vol/mcap | 24h move |
|---|---|---|---|---|
| Mina Protocol (MINA) | #344 | $55.1M | 1.95x | +22.5% |
| HOME (HOME) | #394 | $44.9M | 1.84x | -27.0% |
| Turbo (TURBO) | #442 | $37.9M | 1.58x | +24.9% |
| RedStone (RED) | #321 | $62.6M | 0.81x | -19.7% |

_⚠️ WATCHLIST ONLY. Volume spikes in small coins are often pumps, listings, or news. Research before touching; never a buy signal by itself._

## 4. Volatility regime (feeds your momentum bot)
- 🔴 **BTC: CHOPPY** — efficiency ratio 0.11, realized vol 10d 56% vs 60d 70%
- 🟡 **ETH: MIXED** — efficiency ratio 0.21, realized vol 10d 39% vs 60d 70%

_TRENDING = momentum strategies feed well. CHOPPY = expect your momentum bot to sit in cash a lot (correct behavior)._

## 5. Stablecoin pegs (mechanical stress gauge)
- 🟢 **FDUSD** $0.9952 (-0.48% vs peg)
- ⚪ **USDT** $0.9991 (-0.09% vs peg)
- ⚪ **USDe** $0.9992 (-0.08% vs peg)
- ⚪ **USDC** $0.9996 (-0.04% vs peg)
- ⚪ **DAI** $1.0000 (+0.00% vs peg)
- ⚪ **PYUSD** $1.0000 (+0.00% vs peg)

_Flags at ±0.3%. Small persistent discounts = redemption friction; large = panic. Tail risk on depegs is total loss - observation, not a trade._

## 6. Volatility spike (dislocation weather siren)
- ⚪ **BTC** 24h vol 78% vs 30d norm 77% (1.0x)
- ⚪ **ETH** 24h vol 72% vs 30d norm 80% (0.9x)

_>2x = markets dislocating; spreads widen and forced flows appear. Expect the momentum bot and basis gaps to behave unusually._

## 7. Funding persistence (days each perp has stayed crowded)
| Perp | Days crowded | Funding now | Worst seen |
|---|---|---|---|
| PF_RIVERUSD | 5 | -150.8% | 250.4% |
| PF_SOLUSD | 2 | -782.7% | 965.1% |
| PF_RAYUSD | 1 | -179.3% | 179.3% |
| PF_NEARUSD | 1 | -52.7% | 52.7% |
| PF_RENDERUSD | 1 | +34.5% | 34.5% |

**Resolved since last scan:** PF_MOVRUSD (crowded 2d, worst 415%), PF_ZROUSD (crowded 1d, worst 45%), PF_UNIUSD (crowded 1d, worst 42%), PF_SUPERUSD (crowded 1d, worst 35%), PF_TRUMPUSD (crowded 2d, worst 35%)

_Persistence separates blips from durable structural payments - the raw evidence file for the funding-harvest hypothesis._

---
_All data from free public endpoints (Kraken, Coinbase, Gemini, CoinGecko). Nothing here is financial advice; flags are conditions to research, not trades to take._
