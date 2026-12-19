# Pond Scanner Report
**Scan time:** 2026-12-19 21:19 UTC

**Flags this scan:** 7 

## 1. Funding skew (crowded positioning)
| | Perp | Annualized funding | 24h vol |
|---|---|---|---|
| 🟢 | PF_MOVRUSD | -258.9% | $527,788 |
| 🟢 | PF_RIVERUSD | -83.4% | $2,320,798 |
| 🟢 | PF_NEARUSD | +30.9% | $1,993,587 |
| 🟢 | PF_ZROUSD | +30.8% | $797,698 |
| ⚪ | PF_UNIUSD | -13.7% | $778,541 |
| ⚪ | PF_MNTUSD | +10.3% | $1,354,831 |
| ⚪ | PF_XTZUSD | +9.4% | $2,433,585 |
| ⚪ | PF_APEUSD | -8.8% | $1,329,006 |

_🟢 = crowd paying >30%/yr to hold a side. Historically mean-reverting; also a froth gauge. Rate math is approximate._

## 2. Cross-exchange basis (US venues)
- ⚪ **BTC** gap **0.022%** (kraken → gemini) — coinbase: $47,183.46, kraken: $47,178.30, gemini: $47,188.69
- ⚪ **ETH** gap **0.015%** (kraken → gemini) — coinbase: $1,556.82, kraken: $1,556.71, gemini: $1,556.95

_Gaps under ~0.3% are normal noise/fees. Persistent large gaps usually mean withdrawal friction somewhere — information either way._

## 3. Small-coin radar (ranks ~250-500, whale-free zone)
| Coin | Rank | Mcap | 24h vol/mcap | 24h move |
|---|---|---|---|---|
| Initia (INIT) | #304 | $70.7M | 1.49x | +24.5% |
| Lista DAO (LISTA) | #431 | $40.2M | 0.71x | -22.1% |
| Lombard (BARD) | #425 | $41.6M | 0.65x | +23.8% |

_⚠️ WATCHLIST ONLY. Volume spikes in small coins are often pumps, listings, or news. Research before touching; never a buy signal by itself._

## 4. Volatility regime (feeds your momentum bot)
- 🟢 **BTC: TRENDING** — efficiency ratio 0.36, realized vol 10d 58% vs 60d 66%
- 🔴 **ETH: CHOPPY** — efficiency ratio 0.10, realized vol 10d 67% vs 60d 69%

_TRENDING = momentum strategies feed well. CHOPPY = expect your momentum bot to sit in cash a lot (correct behavior)._

## 5. Stablecoin pegs (mechanical stress gauge)
- ⚪ **FDUSD** $0.9979 (-0.21% vs peg)
- ⚪ **USDT** $0.9994 (-0.06% vs peg)
- ⚪ **USDe** $0.9996 (-0.04% vs peg)
- ⚪ **USDC** $0.9997 (-0.03% vs peg)
- ⚪ **DAI** $0.9999 (-0.01% vs peg)
- ⚪ **PYUSD** $1.0000 (+0.00% vs peg)

_Flags at ±0.3%. Small persistent discounts = redemption friction; large = panic. Tail risk on depegs is total loss - observation, not a trade._

## 6. Volatility spike (dislocation weather siren)
- ⚪ **BTC** 24h vol 47% vs 30d norm 82% (0.6x)
- ⚪ **ETH** 24h vol 56% vs 30d norm 86% (0.6x)

_>2x = markets dislocating; spreads widen and forced flows appear. Expect the momentum bot and basis gaps to behave unusually._

## 7. Funding persistence (days each perp has stayed crowded)
| Perp | Days crowded | Funding now | Worst seen |
|---|---|---|---|
| PF_MOVRUSD | 1 | -258.9% | 258.9% |
| PF_RIVERUSD | 1 | -83.4% | 83.4% |
| PF_NEARUSD | 1 | +30.9% | 30.9% |
| PF_ZROUSD | 1 | +30.8% | 30.8% |

**Resolved since last scan:** PF_SOLUSD (crowded 1d, worst 547%), PF_MNTUSD (crowded 1d, worst 73%), PF_SUIUSD (crowded 1d, worst 34%)

_Persistence separates blips from durable structural payments - the raw evidence file for the funding-harvest hypothesis._

---
_All data from free public endpoints (Kraken, Coinbase, Gemini, CoinGecko). Nothing here is financial advice; flags are conditions to research, not trades to take._
