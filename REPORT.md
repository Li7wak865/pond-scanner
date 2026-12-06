# Pond Scanner Report
**Scan time:** 2026-12-06 07:36 UTC

**Flags this scan:** 11 

## 1. Funding skew (crowded positioning)
| | Perp | Annualized funding | 24h vol |
|---|---|---|---|
| 🟢 | PF_SOLUSD | +710.0% | $1,041,725 |
| 🟢 | PF_AVAXUSD | -112.0% | $618,271 |
| 🟢 | PF_RIVERUSD | -87.9% | $2,294,413 |
| 🟢 | PF_UNIUSD | +72.1% | $583,804 |
| 🟢 | PF_FILUSD | -36.3% | $3,178,476 |
| 🟢 | PF_TRUMPUSD | -31.1% | $834,332 |
| ⚪ | PF_ZROUSD | -27.5% | $563,590 |
| ⚪ | PF_VIRTUALUSD | -18.8% | $893,227 |

_🟢 = crowd paying >30%/yr to hold a side. Historically mean-reverting; also a froth gauge. Rate math is approximate._

## 2. Cross-exchange basis (US venues)
- ⚪ **BTC** gap **0.047%** (coinbase → gemini) — coinbase: $43,825.23, kraken: $43,844.70, gemini: $43,846.00
- ⚪ **ETH** gap **0.162%** (coinbase → gemini) — coinbase: $1,392.75, kraken: $1,394.39, gemini: $1,395.00

_Gaps under ~0.3% are normal noise/fees. Persistent large gaps usually mean withdrawal friction somewhere — information either way._

## 3. Small-coin radar (ranks ~250-500, whale-free zone)
| Coin | Rank | Mcap | 24h vol/mcap | 24h move |
|---|---|---|---|---|
| Nervos Network (CKB) | #253 | $80.6M | 2.03x | +48.5% |
| ZKsync (ZK) | #292 | $68.3M | 0.70x | +16.4% |

_⚠️ WATCHLIST ONLY. Volume spikes in small coins are often pumps, listings, or news. Research before touching; never a buy signal by itself._

## 4. Volatility regime (feeds your momentum bot)
- 🟢 **BTC: TRENDING** — efficiency ratio 0.69, realized vol 10d 95% vs 60d 56%
- 🟢 **ETH: TRENDING** — efficiency ratio 0.52, realized vol 10d 83% vs 60d 60%

_TRENDING = momentum strategies feed well. CHOPPY = expect your momentum bot to sit in cash a lot (correct behavior)._

## 5. Stablecoin pegs (mechanical stress gauge)
- 🟢 **FDUSD** $0.9920 (-0.80% vs peg)
- ⚪ **USDe** $0.9990 (-0.10% vs peg)
- ⚪ **USDT** $0.9992 (-0.08% vs peg)
- ⚪ **USDC** $0.9996 (-0.04% vs peg)
- ⚪ **DAI** $1.0000 (+0.00% vs peg)
- ⚪ **PYUSD** $1.0000 (+0.00% vs peg)

_Flags at ±0.3%. Small persistent discounts = redemption friction; large = panic. Tail risk on depegs is total loss - observation, not a trade._

## 6. Volatility spike (dislocation weather siren)
- 🟢 **BTC** 24h vol 154% vs 30d norm 75% (2.1x)
- 🟢 **ETH** 24h vol 183% vs 30d norm 84% (2.2x)

_>2x = markets dislocating; spreads widen and forced flows appear. Expect the momentum bot and basis gaps to behave unusually._

## 7. Funding persistence (days each perp has stayed crowded)
| Perp | Days crowded | Funding now | Worst seen |
|---|---|---|---|
| PF_RIVERUSD | 3 | -87.9% | 200.1% |
| PF_UNIUSD | 3 | +72.1% | 95.8% |
| PF_SOLUSD | 2 | +710.0% | 710.0% |
| PF_AVAXUSD | 1 | -112.0% | 112.0% |
| PF_FILUSD | 1 | -36.3% | 36.3% |
| PF_TRUMPUSD | 1 | -31.1% | 31.1% |

**Resolved since last scan:** PF_RUNEUSD (crowded 2d, worst 144%), PF_RAYUSD (crowded 4d, worst 360%), PF_LINKUSD (crowded 2d, worst 254%)

_Persistence separates blips from durable structural payments - the raw evidence file for the funding-harvest hypothesis._

---
_All data from free public endpoints (Kraken, Coinbase, Gemini, CoinGecko). Nothing here is financial advice; flags are conditions to research, not trades to take._
