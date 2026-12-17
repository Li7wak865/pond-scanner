# Pond Scanner Report
**Scan time:** 2026-12-17 13:08 UTC

**Flags this scan:** 7 

## 1. Funding skew (crowded positioning)
| | Perp | Annualized funding | 24h vol |
|---|---|---|---|
| 🟢 | PF_MOVRUSD | -500.9% | $1,607,438 |
| 🟢 | PF_SOLUSD | -327.9% | $946,329 |
| 🟢 | PF_NEARUSD | -50.6% | $3,187,740 |
| 🟢 | PF_ICPUSD | -35.3% | $958,125 |
| ⚪ | PF_ZROUSD | +17.6% | $991,271 |
| ⚪ | PF_FILUSD | +13.0% | $3,195,727 |
| ⚪ | PF_PONSUSD | +12.3% | $3,884,571 |
| ⚪ | PF_WLDUSD | -11.2% | $5,421,721 |

_🟢 = crowd paying >30%/yr to hold a side. Historically mean-reverting; also a froth gauge. Rate math is approximate._

## 2. Cross-exchange basis (US venues)
- ⚪ **BTC** gap **0.023%** (gemini → kraken) — coinbase: $45,494.75, kraken: $45,502.70, gemini: $45,492.14
- ⚪ **ETH** gap **0.050%** (kraken → coinbase) — coinbase: $1,439.44, kraken: $1,438.72, gemini: $1,438.91

_Gaps under ~0.3% are normal noise/fees. Persistent large gaps usually mean withdrawal friction somewhere — information either way._

## 3. Small-coin radar (ranks ~250-500, whale-free zone)
| Coin | Rank | Mcap | 24h vol/mcap | 24h move |
|---|---|---|---|---|
| Notcoin (NOT) | #475 | $33.7M | 2.12x | +53.2% |
| Initia (INIT) | #387 | $47.2M | 1.47x | +32.1% |
| Semicon Bull 3X ETF (bStocks Tokenized ETF) (SOXLB) | #360 | $51.9M | 1.37x | +17.4% |

_⚠️ WATCHLIST ONLY. Volume spikes in small coins are often pumps, listings, or news. Research before touching; never a buy signal by itself._

## 4. Volatility regime (feeds your momentum bot)
- 🟢 **BTC: TRENDING** — efficiency ratio 0.41, realized vol 10d 70% vs 60d 65%
- 🟡 **ETH: MIXED** — efficiency ratio 0.26, realized vol 10d 67% vs 60d 67%

_TRENDING = momentum strategies feed well. CHOPPY = expect your momentum bot to sit in cash a lot (correct behavior)._

## 5. Stablecoin pegs (mechanical stress gauge)
- ⚪ **FDUSD** $0.9978 (-0.22% vs peg)
- ⚪ **USDT** $0.9992 (-0.08% vs peg)
- ⚪ **USDe** $0.9995 (-0.05% vs peg)
- ⚪ **USDC** $0.9996 (-0.04% vs peg)
- ⚪ **DAI** $1.0000 (+0.00% vs peg)
- ⚪ **PYUSD** $1.0000 (+0.00% vs peg)

_Flags at ±0.3%. Small persistent discounts = redemption friction; large = panic. Tail risk on depegs is total loss - observation, not a trade._

## 6. Volatility spike (dislocation weather siren)
- ⚪ **BTC** 24h vol 66% vs 30d norm 81% (0.8x)
- ⚪ **ETH** 24h vol 82% vs 30d norm 84% (1.0x)

_>2x = markets dislocating; spreads widen and forced flows appear. Expect the momentum bot and basis gaps to behave unusually._

## 7. Funding persistence (days each perp has stayed crowded)
| Perp | Days crowded | Funding now | Worst seen |
|---|---|---|---|
| PF_NEARUSD | 2 | -50.6% | 63.4% |
| PF_MOVRUSD | 1 | -500.9% | 500.9% |
| PF_SOLUSD | 1 | -327.9% | 820.8% |
| PF_ICPUSD | 1 | -35.3% | 44.5% |

_Persistence separates blips from durable structural payments - the raw evidence file for the funding-harvest hypothesis._

---
_All data from free public endpoints (Kraken, Coinbase, Gemini, CoinGecko). Nothing here is financial advice; flags are conditions to research, not trades to take._
