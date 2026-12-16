# Pond Scanner Report
**Scan time:** 2026-12-16 21:04 UTC

**Flags this scan:** 4 

## 1. Funding skew (crowded positioning)
| | Perp | Annualized funding | 24h vol |
|---|---|---|---|
| 🟢 | PF_NEARUSD | -56.3% | $3,712,741 |
| ⚪ | PF_IMXUSD | -29.1% | $967,256 |
| ⚪ | PF_RIVERUSD | +24.6% | $3,481,884 |
| ⚪ | PF_CFGUSD | -23.9% | $601,630 |
| ⚪ | PF_ICPUSD | -22.7% | $1,526,061 |
| ⚪ | PF_SUIUSD | -17.7% | $9,061,385 |
| ⚪ | PF_VIRTUALUSD | -13.7% | $733,831 |
| ⚪ | PF_PONSUSD | +8.6% | $2,597,802 |

_🟢 = crowd paying >30%/yr to hold a side. Historically mean-reverting; also a froth gauge. Rate math is approximate._

## 2. Cross-exchange basis (US venues)
- ⚪ **BTC** gap **0.135%** (coinbase → gemini) — coinbase: $43,720.44, kraken: $43,726.30, gemini: $43,779.35
- ⚪ **ETH** gap **0.141%** (coinbase → gemini) — coinbase: $1,351.39, kraken: $1,351.39, gemini: $1,353.29

_Gaps under ~0.3% are normal noise/fees. Persistent large gaps usually mean withdrawal friction somewhere — information either way._

## 3. Small-coin radar (ranks ~250-500, whale-free zone)
| Coin | Rank | Mcap | 24h vol/mcap | 24h move |
|---|---|---|---|---|
| Semicon Bull 3X ETF (bStocks Tokenized ETF) (SOXLB) | #379 | $48.0M | 1.29x | +17.9% |
| Lombard (BARD) | #466 | $33.8M | 1.05x | +22.0% |

_⚠️ WATCHLIST ONLY. Volume spikes in small coins are often pumps, listings, or news. Research before touching; never a buy signal by itself._

## 4. Volatility regime (feeds your momentum bot)
- 🟢 **BTC: TRENDING** — efficiency ratio 0.48, realized vol 10d 68% vs 60d 65%
- 🟢 **ETH: TRENDING** — efficiency ratio 0.42, realized vol 10d 57% vs 60d 65%

_TRENDING = momentum strategies feed well. CHOPPY = expect your momentum bot to sit in cash a lot (correct behavior)._

## 5. Stablecoin pegs (mechanical stress gauge)
- 🟢 **FDUSD** $0.9945 (-0.55% vs peg)
- ⚪ **USDT** $0.9989 (-0.11% vs peg)
- ⚪ **USDe** $0.9993 (-0.07% vs peg)
- ⚪ **USDC** $0.9995 (-0.05% vs peg)
- ⚪ **DAI** $1.0000 (+0.00% vs peg)
- ⚪ **PYUSD** $1.0000 (+0.00% vs peg)

_Flags at ±0.3%. Small persistent discounts = redemption friction; large = panic. Tail risk on depegs is total loss - observation, not a trade._

## 6. Volatility spike (dislocation weather siren)
- ⚪ **BTC** 24h vol 69% vs 30d norm 81% (0.9x)
- ⚪ **ETH** 24h vol 85% vs 30d norm 84% (1.0x)

_>2x = markets dislocating; spreads widen and forced flows appear. Expect the momentum bot and basis gaps to behave unusually._

## 7. Funding persistence (days each perp has stayed crowded)
| Perp | Days crowded | Funding now | Worst seen |
|---|---|---|---|
| PF_NEARUSD | 1 | -56.3% | 56.3% |

**Resolved since last scan:** PF_SOLUSD (crowded 3d, worst 457%), PF_ICPUSD (crowded 2d, worst 94%), PF_CFGUSD (crowded 2d, worst 201%), PF_RIVERUSD (crowded 1d, worst 38%), PF_TRUMPUSD (crowded 1d, worst 37%), PF_IMXUSD (crowded 1d, worst 37%)

_Persistence separates blips from durable structural payments - the raw evidence file for the funding-harvest hypothesis._

---
_All data from free public endpoints (Kraken, Coinbase, Gemini, CoinGecko). Nothing here is financial advice; flags are conditions to research, not trades to take._
