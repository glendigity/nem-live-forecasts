# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-19T09:05:00+11:00`
- **Published (Sydney):** `2026-12-19T08:58:04.125327+11:00` (**`+116s`** before interval start)
- **SHA-256 Digest:** `df2f8baae72569066c15f839960d0b684ea93679d3513448dc74a4acc81cdbb8`
- **DigiCert Timestamp Proof:** `receipts/20261219/seal-20261219-0905.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 103.39 | **103.59** | 85.9 / 102.9 / 123.9 | +0.0 MW | +0.0 MW |
| **QLD1** | 67.23 | **60.17** | 48.0 / 60.4 / 71.6 | +0.0 MW | +0.0 MW |
| **SA1** | -15.42 | **-17.02** | -27.4 / -16.2 / -9.6 | +0.0 MW | +0.0 MW |
| **TAS1** | -8.00 | **-13.62** | -29.6 / -12.5 / -1.3 | +0.0 MW | +0.0 MW |
| **VIC1** | -7.51 | **-11.18** | -24.2 / -10.3 / -1.3 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-19 08:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2740` (`v3`: 825 · `v4`: 1516 · `v5`: 399)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,242,287.27` vs AEMO Baseline `A$1,019,262.41` (**+223,024.86**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,222,468.48` vs AEMO Baseline `A$999,201.68` (**+223,266.80**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$31,682.33` vs AEMO Baseline `A$36,683.96` (**-5,001.63**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,247,697.64` (`141.9 MWh`) vs AEMO Baseline `A$1,028,677.82` (`127.7 MWh`) (**+219,019.81**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.12 | 11.20 | -30.5% |
| QLD1 | 14.07 | 10.28 | -26.9% |
| SA1 | 39.75 | 33.44 | -15.9% |
| TAS1 | 15.19 | 11.91 | -21.6% |
| VIC1 | 15.58 | 12.59 | -19.2% |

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
