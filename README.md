# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-07T22:15:00+11:00`
- **Published (Sydney):** `2026-12-07T22:07:12.856886+11:00` (**`+168s`** before interval start)
- **SHA-256 Digest:** `4deb6860df76482af385303ee81313ef13c5eace0ec7f8b80cc58c1600634647`
- **DigiCert Timestamp Proof:** `receipts/20261207/seal-20261207-2215.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 113.25 | **113.38** | 104.0 / 113.7 / 122.0 | +0.0 MW | +0.0 MW |
| **QLD1** | 113.73 | **125.95** | 115.1 / 125.5 / 138.4 | +0.0 MW | +0.0 MW |
| **SA1** | 170.10 | **129.74** | 79.6 / 131.8 / 174.6 | +0.0 MW | -0.0 MW |
| **TAS1** | 93.30 | **96.49** | 88.8 / 96.1 / 105.3 | +0.0 MW | +0.0 MW |
| **VIC1** | 100.98 | **103.95** | 90.7 / 104.7 / 115.0 | +0.0 MW | +0.0 MW |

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
