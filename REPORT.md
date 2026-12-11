# Pond Scanner Report
**Scan time:** 2026-12-11 15:08 UTC

**Flags this scan:** 10 

## 1. Funding skew (crowded positioning)
| | Perp | Annualized funding | 24h vol |
|---|---|---|---|
| 🟢 | PF_SOLUSD | +125.8% | $728,539 |
| 🟢 | PF_ICPUSD | +89.5% | $798,091 |
| 🟢 | PF_NEARUSD | +49.1% | $2,405,425 |
| 🟢 | PF_RIVERUSD | +46.9% | $4,671,615 |
| ⚪ | PF_GRASSUSD | -20.7% | $502,650 |
| ⚪ | PF_APEUSD | -13.0% | $7,690,668 |
| ⚪ | PF_TRXUSD | -12.3% | $1,520,926 |
| ⚪ | PF_VIRTUALUSD | +8.0% | $1,090,036 |

_🟢 = crowd paying >30%/yr to hold a side. Historically mean-reverting; also a froth gauge. Rate math is approximate._

## 2. Cross-exchange basis (US venues)
- ⚪ **BTC** gap **0.046%** (gemini → coinbase) — coinbase: $45,849.52, kraken: $45,846.90, gemini: $45,828.66
- ⚪ **ETH** gap **0.057%** (kraken → gemini) — coinbase: $1,417.07, kraken: $1,416.60, gemini: $1,417.41

_Gaps under ~0.3% are normal noise/fees. Persistent large gaps usually mean withdrawal friction somewhere — information either way._

## 3. Small-coin radar (ranks ~250-500, whale-free zone)
| Coin | Rank | Mcap | 24h vol/mcap | 24h move |
|---|---|---|---|---|
| Apro (AT) | #390 | $46.4M | 2.98x | +250.7% |
| OpenEden (EDEN) | #463 | $35.4M | 2.12x | -26.3% |
| Lombard (BARD) | #489 | $32.3M | 1.17x | +35.5% |
| ZetaChain (ZETA) | #384 | $48.2M | 0.50x | -18.7% |
| River (RIVER) | #432 | $38.8M | 0.50x | +45.2% |

_⚠️ WATCHLIST ONLY. Volume spikes in small coins are often pumps, listings, or news. Research before touching; never a buy signal by itself._

## 4. Volatility regime (feeds your momentum bot)
- 🟢 **BTC: TRENDING** — efficiency ratio 0.41, realized vol 10d 127% vs 60d 64%
- 🟡 **ETH: MIXED** — efficiency ratio 0.33, realized vol 10d 103% vs 60d 64%

_TRENDING = momentum strategies feed well. CHOPPY = expect your momentum bot to sit in cash a lot (correct behavior)._

## 5. Stablecoin pegs (mechanical stress gauge)
- 🟢 **FDUSD** $0.9957 (-0.43% vs peg)
- ⚪ **USDe** $0.9993 (-0.07% vs peg)
- ⚪ **USDT** $0.9994 (-0.06% vs peg)
- ⚪ **USDC** $0.9998 (-0.02% vs peg)
- ⚪ **PYUSD** $1.0000 (-0.00% vs peg)
- ⚪ **DAI** $1.0000 (+0.00% vs peg)

_Flags at ±0.3%. Small persistent discounts = redemption friction; large = panic. Tail risk on depegs is total loss - observation, not a trade._

## 6. Volatility spike (dislocation weather siren)
- ⚪ **BTC** 24h vol 59% vs 30d norm 81% (0.7x)
- ⚪ **ETH** 24h vol 65% vs 30d norm 87% (0.7x)

_>2x = markets dislocating; spreads widen and forced flows appear. Expect the momentum bot and basis gaps to behave unusually._

## 7. Funding persistence (days each perp has stayed crowded)
| Perp | Days crowded | Funding now | Worst seen |
|---|---|---|---|
| PF_SOLUSD | 2 | +125.8% | 474.9% |
| PF_RIVERUSD | 2 | +46.9% | 58.5% |
| PF_ICPUSD | 1 | +89.5% | 89.5% |
| PF_NEARUSD | 1 | +49.1% | 49.1% |

**Resolved since last scan:** PF_TRUMPUSD (crowded 2d, worst 49%)

_Persistence separates blips from durable structural payments - the raw evidence file for the funding-harvest hypothesis._

---
_All data from free public endpoints (Kraken, Coinbase, Gemini, CoinGecko). Nothing here is financial advice; flags are conditions to research, not trades to take._
