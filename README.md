# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-31T09:00:00+11:00`
- **Published (Sydney):** `2026-12-31T08:52:11.736282+11:00` (**`+169s`** before interval start)
- **SHA-256 Digest:** `860710603906408f7deebb6c5c500321a782be34fb067b1900237e69bacb66e4`
- **DigiCert Timestamp Proof:** `receipts/20261231/seal-20261231-0900.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 69.52 | **75.85** | 65.3 / 74.8 / 90.3 | +0.0 MW | +0.0 MW |
| **QLD1** | 56.66 | **58.04** | 50.7 / 57.5 / 67.5 | +0.0 MW | +0.0 MW |
| **SA1** | -7.67 | **16.87** | -7.3 / 12.9 / 54.2 | +0.0 MW | +0.0 MW |
| **TAS1** | 16.04 | **26.29** | 9.5 / 24.0 / 51.2 | +0.0 MW | -100.0 MW |
| **VIC1** | 15.00 | **19.85** | 12.4 / 19.0 / 30.2 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-31 08:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6029` (`v3`: 825 · `v4`: 1516 · `v5`: 3688)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,405,335.60` vs AEMO Baseline `A$2,008,823.40` (**+396,512.21**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,360,520.98` vs AEMO Baseline `A$1,966,932.69` (**+393,588.29**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$60,804.77` vs AEMO Baseline `A$69,623.62` (**-8,818.85**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,416,458.16` (`291.7 MWh`) vs AEMO Baseline `A$2,018,512.58` (`102.6 MWh`) (**+397,945.58**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.04 | 9.24 | -23.3% |
| QLD1 | 10.95 | 8.13 | -25.7% |
| SA1 | 26.73 | 21.61 | -19.1% |
| TAS1 | 19.75 | 13.57 | -31.3% |
| VIC1 | 23.08 | 16.58 | -28.2% |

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
