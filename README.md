# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-24T13:25:00+11:00`
- **Published (Sydney):** `2026-12-24T13:17:12.222754+11:00` (**`+168s`** before interval start)
- **SHA-256 Digest:** `6631d53aba874985c82852e2641c4e6f702026b401ba4e55f2172f39fb92139f`
- **DigiCert Timestamp Proof:** `receipts/20261224/seal-20261224-1325.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 51.00 | **58.41** | 49.5 / 57.4 / 70.7 | +0.0 MW | +0.0 MW |
| **QLD1** | 45.08 | **51.71** | 43.4 / 50.6 / 63.5 | +0.0 MW | +0.0 MW |
| **SA1** | -7.10 | **-7.86** | -13.6 / -7.9 / -2.2 | +0.0 MW | +0.0 MW |
| **TAS1** | -16.06 | **-19.66** | -27.8 / -19.5 / -12.1 | +0.0 MW | +0.0 MW |
| **VIC1** | -15.03 | **-18.41** | -26.2 / -18.0 / -12.0 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-24 13:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4180` (`v3`: 825 · `v4`: 1516 · `v5`: 1839)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,855,746.26` vs AEMO Baseline `A$1,562,006.69` (**+293,739.57**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,824,438.35` vs AEMO Baseline `A$1,531,531.83` (**+292,906.52**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$45,770.85` vs AEMO Baseline `A$51,909.05` (**-6,138.20**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,877,824.44` (`635.0 MWh`) vs AEMO Baseline `A$1,579,203.63` (`297.4 MWh`) (**+298,620.81**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.55 | 9.97 | -26.4% |
| QLD1 | 11.59 | 8.63 | -25.6% |
| SA1 | 32.68 | 27.04 | -17.3% |
| TAS1 | 19.45 | 13.72 | -29.5% |
| VIC1 | 25.28 | 18.13 | -28.3% |

---

## Independent Verification

Every 5-minute JSON receipt in `receipts/` is paired with a signed DigiCert RFC-3161 `.tsr` proof. Verify any interval offline:
```bash
openssl ts -reply -in receipts/YYYYMMDD/seal-YYYYMMDD-HHMM.tsr -text | grep -E 'Time stamp|Message data'
```

## Methodology

- **Public data only:** Uses strictly pre-gate-closure NEMWEB public feeds (`DispatchIS`, `DispatchSCADA`, `P5MIN`, `PredispatchIS`; unit-confidential constraint rows excluded).
- **Apples-to-apples benchmark:** Both strategies control an identical `100 MW / 200 MWh` battery (85% round-trip efficiency, `A$10/MWh` discharge wear, `A$1/MWh` slippage) with zero manual overrides.
- **Automated settlement:** Settled every 30 minutes against official `DispatchIS` actuals. Only strictly pre-outcome intervals count toward the scorecard.

## 30-Day Shadow-Mode Pilots

Interested in benchmarking **NEM PricePredict** against your incumbent autobidder on your own BESS or VPP asset specs? Email **glen.maisey@gmail.com**.
