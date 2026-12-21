# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-22T07:50:00+11:00`
- **Published (Sydney):** `2026-12-22T07:42:08.633288+11:00` (**`+172s`** before interval start)
- **SHA-256 Digest:** `2a33469eae0bf28fbf9ab9f8a37f668974491b0e9983aab19b323f64346e0606`
- **DigiCert Timestamp Proof:** `receipts/20261222/seal-20261222-0750.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 66.03 | **65.73** | 54.9 / 65.9 / 76.2 | +0.0 MW | +0.0 MW |
| **QLD1** | 61.80 | **64.34** | 54.9 / 63.9 / 74.9 | +0.0 MW | +0.0 MW |
| **SA1** | -5.78 | **-9.15** | -18.0 / -8.4 / -3.3 | +0.0 MW | +0.0 MW |
| **TAS1** | -5.89 | **14.39** | -2.9 / 11.8 / 38.8 | +0.0 MW | -100.0 MW |
| **VIC1** | -6.41 | **13.89** | -3.4 / 13.3 / 32.0 | +0.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-22 07:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3563` (`v3`: 825 · `v4`: 1516 · `v5`: 1222)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,510,585.86` vs AEMO Baseline `A$1,258,758.14` (**+251,827.72**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,484,807.11` vs AEMO Baseline `A$1,233,032.02` (**+251,775.09**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$38,935.39` vs AEMO Baseline `A$44,906.07` (**-5,970.69**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,519,948.58` (`329.9 MWh`) vs AEMO Baseline `A$1,270,635.94` (`262.4 MWh`) (**+249,312.64**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.40 | 10.33 | -28.3% |
| QLD1 | 12.32 | 9.11 | -26.0% |
| SA1 | 33.84 | 27.86 | -17.7% |
| TAS1 | 16.25 | 12.49 | -23.1% |
| VIC1 | 17.71 | 13.07 | -26.2% |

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
