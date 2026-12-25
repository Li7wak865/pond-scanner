# Pond Scanner Report
**Scan time:** 2026-12-25 22:57 UTC

**Flags this scan:** 6 

## 1. Funding skew (crowded positioning)
| | Perp | Annualized funding | 24h vol |
|---|---|---|---|
| 🟢 | PF_SOLUSD | +804.6% | $974,131 |
| 🟢 | PF_SUPERUSD | -66.7% | $3,547,337 |
| 🟢 | PF_RIVERUSD | +59.7% | $1,261,044 |
| 🟢 | PF_NEARUSD | +31.6% | $1,430,053 |
| ⚪ | PF_CATIUSD | -21.5% | $19,868,130 |
| ⚪ | PF_XRPUSD | +14.8% | $16,329,593 |
| ⚪ | PF_ONDOUSD | -12.8% | $6,665,458 |
| ⚪ | PF_SUIUSD | +11.5% | $3,628,155 |

_🟢 = crowd paying >30%/yr to hold a side. Historically mean-reverting; also a froth gauge. Rate math is approximate._

## 2. Cross-exchange basis (US venues)
- ⚪ **BTC** gap **0.029%** (coinbase → gemini) — coinbase: $49,860.83, kraken: $49,864.40, gemini: $49,875.12
- ⚪ **ETH** gap **0.024%** (gemini → kraken) — coinbase: $1,586.67, kraken: $1,586.94, gemini: $1,586.56

_Gaps under ~0.3% are normal noise/fees. Persistent large gaps usually mean withdrawal friction somewhere — information either way._

## 3. Small-coin radar (ranks ~250-500, whale-free zone)
| Coin | Rank | Mcap | 24h vol/mcap | 24h move |
|---|---|---|---|---|
| Catizen (CATI) | #471 | $34.9M | 1.92x | +23.9% |
| ETHGas (GWEI) | #439 | $38.4M | 0.75x | +33.1% |

_⚠️ WATCHLIST ONLY. Volume spikes in small coins are often pumps, listings, or news. Research before touching; never a buy signal by itself._

## 4. Volatility regime (feeds your momentum bot)
- 🟡 **BTC: MIXED** — efficiency ratio 0.25, realized vol 10d 55% vs 60d 69%
- 🟡 **ETH: MIXED** — efficiency ratio 0.31, realized vol 10d 59% vs 60d 70%

_TRENDING = momentum strategies feed well. CHOPPY = expect your momentum bot to sit in cash a lot (correct behavior)._

## 5. Stablecoin pegs (mechanical stress gauge)
- ⚪ **FDUSD** $0.9978 (-0.22% vs peg)
- ⚪ **USDT** $0.9994 (-0.06% vs peg)
- ⚪ **USDC** $0.9997 (-0.03% vs peg)
- ⚪ **USDe** $0.9998 (-0.02% vs peg)
- ⚪ **PYUSD** $0.9998 (-0.02% vs peg)
- ⚪ **DAI** $1.0000 (+0.00% vs peg)

_Flags at ±0.3%. Small persistent discounts = redemption friction; large = panic. Tail risk on depegs is total loss - observation, not a trade._

## 6. Volatility spike (dislocation weather siren)
- ⚪ **BTC** 24h vol 37% vs 30d norm 78% (0.5x)
- ⚪ **ETH** 24h vol 47% vs 30d norm 81% (0.6x)

_>2x = markets dislocating; spreads widen and forced flows appear. Expect the momentum bot and basis gaps to behave unusually._

## 7. Funding persistence (days each perp has stayed crowded)
| Perp | Days crowded | Funding now | Worst seen |
|---|---|---|---|
| PF_SOLUSD | 2 | +804.6% | 804.6% |
| PF_RIVERUSD | 2 | +59.7% | 177.9% |
| PF_SUPERUSD | 1 | -66.7% | 159.6% |
| PF_NEARUSD | 1 | +31.6% | 31.6% |

**Resolved since last scan:** PF_CATIUSD (crowded 1d, worst 49%), PF_BATUSD (crowded 1d, worst 33%)

_Persistence separates blips from durable structural payments - the raw evidence file for the funding-harvest hypothesis._

---
_All data from free public endpoints (Kraken, Coinbase, Gemini, CoinGecko). Nothing here is financial advice; flags are conditions to research, not trades to take._
