# Pond Scanner Report
**Scan time:** 2026-11-28 20:05 UTC

**Flags this scan:** 4 

## 1. Funding skew (crowded positioning)
| | Perp | Annualized funding | 24h vol |
|---|---|---|---|
| 🟢 | PF_TRUMPUSD | -50.3% | $3,954,289 |
| 🟢 | PF_CFGUSD | -48.7% | $2,747,920 |
| 🟢 | PF_NEARUSD | +34.1% | $1,737,513 |
| ⚪ | PF_FILUSD | -20.5% | $1,146,507 |
| ⚪ | PF_DOTUSD | -12.0% | $1,618,338 |
| ⚪ | PF_WIFUSD | -10.7% | $6,576,968 |
| ⚪ | PF_LDOUSD | +9.3% | $4,054,087 |
| ⚪ | PF_XRPUSD | +9.2% | $3,624,941 |

_🟢 = crowd paying >30%/yr to hold a side. Historically mean-reverting; also a froth gauge. Rate math is approximate._

## 2. Cross-exchange basis (US venues)
- ⚪ **BTC** gap **0.015%** (coinbase → gemini) — coinbase: $59,303.16, kraken: $59,310.60, gemini: $59,311.92
- ⚪ **ETH** gap **0.056%** (coinbase → gemini) — coinbase: $1,645.41, kraken: $1,645.46, gemini: $1,646.33

_Gaps under ~0.3% are normal noise/fees. Persistent large gaps usually mean withdrawal friction somewhere — information either way._

## 3. Small-coin radar (ranks ~250-500, whale-free zone)
Nothing unusual. ⚪

## 4. Volatility regime (feeds your momentum bot)
- 🟢 **BTC: TRENDING** — efficiency ratio 0.60, realized vol 10d 39% vs 60d 38%
- 🟢 **ETH: TRENDING** — efficiency ratio 0.55, realized vol 10d 56% vs 60d 51%

_TRENDING = momentum strategies feed well. CHOPPY = expect your momentum bot to sit in cash a lot (correct behavior)._

## 5. Stablecoin pegs (mechanical stress gauge)
- 🟢 **FDUSD** $0.9954 (-0.46% vs peg)
- ⚪ **USDT** $0.9994 (-0.06% vs peg)
- ⚪ **USDC** $0.9998 (-0.02% vs peg)
- ⚪ **USDe** $0.9999 (-0.01% vs peg)
- ⚪ **DAI** $1.0000 (+0.00% vs peg)
- ⚪ **PYUSD** $1.0000 (+0.00% vs peg)

_Flags at ±0.3%. Small persistent discounts = redemption friction; large = panic. Tail risk on depegs is total loss - observation, not a trade._

## 6. Volatility spike (dislocation weather siren)
- ⚪ **BTC** 24h vol 25% vs 30d norm 57% (0.4x)
- ⚪ **ETH** 24h vol 25% vs 30d norm 69% (0.4x)

_>2x = markets dislocating; spreads widen and forced flows appear. Expect the momentum bot and basis gaps to behave unusually._

## 7. Funding persistence (days each perp has stayed crowded)
| Perp | Days crowded | Funding now | Worst seen |
|---|---|---|---|
| PF_TRUMPUSD | 1 | -50.3% | 122.2% |
| PF_CFGUSD | 1 | -48.7% | 90.6% |
| PF_NEARUSD | 1 | +34.1% | 120.5% |

**Resolved since last scan:** PF_SOLUSD (crowded 1d, worst 109%), PF_UNIUSD (crowded 4d, worst 112%), PF_WLFIUSD (crowded 1d, worst 37%)

_Persistence separates blips from durable structural payments - the raw evidence file for the funding-harvest hypothesis._

---
_All data from free public endpoints (Kraken, Coinbase, Gemini, CoinGecko). Nothing here is financial advice; flags are conditions to research, not trades to take._
