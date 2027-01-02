# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2027-01-02T20:50:00+11:00`
- **Published (Sydney):** `2027-01-02T20:42:13.006174+11:00` (**`+167s`** before interval start)
- **SHA-256 Digest:** `17787d1a9a48ebb3491c1f364bcbb24042bd262ac97979e86c00a7c9d5dd60ef`
- **DigiCert Timestamp Proof:** `receipts/20270102/seal-20270102-2050.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 83.50 | **78.96** | 71.5 / 79.2 / 86.0 | +0.0 MW | +0.0 MW |
| **QLD1** | 70.00 | **72.80** | 66.7 / 72.6 / 79.6 | +0.0 MW | +0.0 MW |
| **SA1** | 98.01 | **92.49** | 81.1 / 92.9 / 102.5 | +0.0 MW | +0.0 MW |
| **TAS1** | 93.85 | **87.81** | 77.3 / 88.5 / 96.2 | +100.0 MW | +100.0 MW |
| **VIC1** | 92.95 | **86.21** | 76.3 / 86.7 / 94.8 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-02 20:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6671` (`v3`: 825 · `v4`: 1516 · `v5`: 4330)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,637,551.93` vs AEMO Baseline `A$2,148,335.60` (**+489,216.33**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,587,760.94` vs AEMO Baseline `A$2,102,330.26` (**+485,430.67**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$65,793.48` vs AEMO Baseline `A$75,025.00` (**-9,231.52**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,682,699.70` (`838.4 MWh`) vs AEMO Baseline `A$2,207,013.41` (`851.1 MWh`) (**+475,686.28**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.51 | 8.91 | -22.5% |
| QLD1 | 10.52 | 7.85 | -25.4% |
| SA1 | 26.18 | 21.42 | -18.2% |
| TAS1 | 18.98 | 13.28 | -30.1% |
| VIC1 | 21.88 | 15.59 | -28.8% |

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
