# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-07T23:10:00+11:00`
- **Published (Sydney):** `2026-12-07T23:02:07.547573+11:00` (**`+173s`** before interval start)
- **SHA-256 Digest:** `144a06d6ab9757c465339b58378bcfc0337397cb39c66ad6c31aba4c6542b259`
- **DigiCert Timestamp Proof:** `receipts/20261207/seal-20261207-2310.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 95.86 | **95.22** | 90.1 / 95.4 / 99.9 | +0.0 MW | +0.0 MW |
| **QLD1** | 93.83 | **99.05** | 94.2 / 98.8 / 104.9 | +0.0 MW | +0.0 MW |
| **SA1** | 127.26 | **108.14** | 81.9 / 108.6 / 133.3 | +0.0 MW | +0.0 MW |
| **TAS1** | 85.24 | **85.08** | 81.9 / 85.2 / 88.0 | +0.0 MW | +0.0 MW |
| **VIC1** | 92.62 | **90.36** | 82.9 / 90.6 / 97.2 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v2`, Strictly Pre-Outcome)

- **Last updated (Sydney):** `2026-12-07 23:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v2` (`input_parity_version=2`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v2`):** `26`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$21,317.46` vs AEMO Baseline `A$11,232.43` (**+10,085.03**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$20,976.58` vs AEMO Baseline `A$10,740.15` (**+10,236.43**)
- **Mark-to-Market Net P&L (incl. SoC inventory):** NEM PricePredict `A$9,415.59` (`386.3 MWh`) vs AEMO Baseline `A$9,168.72` (`495.9 MWh`) (**+246.86**)
- **Archived pre-fix (`v1`) intervals (not pooled above):** `144`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.01 | 8.07 | -32.8% |
| QLD1 | 10.09 | 7.98 | -20.9% |
| SA1 | 82.35 | 34.61 | -58.0% |
| TAS1 | 16.11 | 16.30 | +1.2% |
| VIC1 | 15.04 | 13.49 | -10.3% |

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
