# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-13T10:40:00+11:00`
- **Published (Sydney):** `2026-12-13T10:32:45.645790+11:00` (**`+135s`** before interval start)
- **SHA-256 Digest:** `03f16a1cc7f3d3ccce191b8b1f7269d5dbb71c12f1c73ee4de46d88dda428a86`
- **DigiCert Timestamp Proof:** `receipts/20261213/seal-20261213-1040.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 74.40 | **77.01** | 67.1 / 77.1 / 87.1 | +0.0 MW | +0.0 MW |
| **QLD1** | 68.57 | **69.34** | 61.7 / 69.3 / 77.6 | +0.0 MW | -100.0 MW |
| **SA1** | 60.01 | **63.62** | 50.2 / 62.8 / 80.0 | +0.0 MW | +0.0 MW |
| **TAS1** | 73.12 | **73.62** | 68.1 / 73.6 / 79.3 | +0.0 MW | +0.0 MW |
| **VIC1** | 70.81 | **71.61** | 62.2 / 71.7 / 81.0 | +0.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-13 10:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1403` (`v3`: 825 · `v4`: 578)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$580,252.32` vs AEMO Baseline `A$469,257.21` (**+110,995.11**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$569,455.23` vs AEMO Baseline `A$458,950.28` (**+110,504.95**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$15,401.68` vs AEMO Baseline `A$16,865.68` (**-1,464.01**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$552,309.32` (`69.1 MWh`) vs AEMO Baseline `A$440,420.29` (`32.7 MWh`) (**+111,889.03**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.88 | 11.41 | -17.8% |
| QLD1 | 14.61 | 10.98 | -24.8% |
| SA1 | 27.51 | 19.81 | -28.0% |
| TAS1 | 14.10 | 12.11 | -14.1% |
| VIC1 | 17.85 | 14.12 | -20.9% |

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
