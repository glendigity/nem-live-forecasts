# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-07T22:30:00+11:00`
- **Published (Sydney):** `2026-12-07T22:22:12.127480+11:00` (**`+168s`** before interval start)
- **SHA-256 Digest:** `98146c3669a84a746ea06d72de3bcd398ea86b66db772974dd3b53caa7d2b433`
- **DigiCert Timestamp Proof:** `receipts/20261207/seal-20261207-2230.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 105.76 | **102.86** | 96.6 / 103.2 / 108.0 | +0.0 MW | +0.0 MW |
| **QLD1** | 105.53 | **110.12** | 104.1 / 110.1 / 116.4 | +0.0 MW | +0.0 MW |
| **SA1** | 166.05 | **125.33** | 89.2 / 124.1 / 165.1 | +0.0 MW | +0.0 MW |
| **TAS1** | 74.37 | **81.83** | 73.5 / 81.6 / 90.9 | +0.0 MW | -100.0 MW |
| **VIC1** | 79.51 | **88.27** | 76.5 / 88.5 / 99.9 | -100.0 MW | -1.6 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v2`, Strictly Pre-Outcome)

- **Last updated (Sydney):** `2026-12-07 22:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v2` (`input_parity_version=2`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v2`):** `14`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$22,232.52` vs AEMO Baseline `A$16,825.41` (**+5,407.11**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$21,916.76` vs AEMO Baseline `A$16,408.26` (**+5,508.50**)
- **Mark-to-Market Net P&L (incl. SoC inventory):** NEM PricePredict `A$4,480.22` (`379.9 MWh`) vs AEMO Baseline `A$8,638.18` (`466.4 MWh`) (**-4,157.96**)
- **Archived pre-fix (`v1`) intervals (not pooled above):** `144`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 17.93 | 10.09 | -43.7% |
| QLD1 | 12.75 | 9.61 | -24.6% |
| SA1 | 93.15 | 39.09 | -58.0% |
| TAS1 | 23.19 | 25.16 | +8.5% |
| VIC1 | 18.50 | 18.63 | +0.7% |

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
