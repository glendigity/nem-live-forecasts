# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-17T03:25:00+11:00`
- **Published (Sydney):** `2026-12-17T03:17:10.425221+11:00` (**`+170s`** before interval start)
- **SHA-256 Digest:** `0ff4bb8cd2d05ed87149ec3ba3244b7e9de1eb8201686366d5ce27af6db40be4`
- **DigiCert Timestamp Proof:** `receipts/20261217/seal-20261217-0325.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 121.97 | **117.81** | 109.3 / 118.2 / 125.1 | +0.0 MW | +0.0 MW |
| **QLD1** | 105.10 | **107.87** | 101.2 / 107.9 / 114.5 | +0.0 MW | +0.0 MW |
| **SA1** | 107.31 | **110.55** | 100.8 / 110.1 / 121.6 | +0.0 MW | +0.0 MW |
| **TAS1** | 99.05 | **95.83** | 87.6 / 96.1 / 103.2 | +0.0 MW | +0.0 MW |
| **VIC1** | 96.20 | **90.69** | 77.9 / 91.1 / 102.2 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-17 03:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `2116` (`v3`: 825 · `v4`: 1291)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,116,285.04` vs AEMO Baseline `A$907,568.52` (**+208,716.51**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,100,347.84` vs AEMO Baseline `A$891,488.59` (**+208,859.25**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$26,090.98` vs AEMO Baseline `A$30,670.85` (**-4,579.87**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,114,907.80` (`377.2 MWh`) vs AEMO Baseline `A$927,192.10` (`536.5 MWh`) (**+187,715.71**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.28 | 11.29 | -30.7% |
| QLD1 | 13.80 | 10.16 | -26.4% |
| SA1 | 48.49 | 40.86 | -15.7% |
| TAS1 | 14.75 | 12.26 | -16.9% |
| VIC1 | 16.80 | 13.44 | -20.0% |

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
