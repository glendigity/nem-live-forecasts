# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-12T08:50:00+11:00`
- **Published (Sydney):** `2026-12-12T08:42:10.921833+11:00` (**`+170s`** before interval start)
- **SHA-256 Digest:** `5822e0989a0eebc9eace41c6cf5f2c7737e76f3d4be828c924277c5aeaf7876e`
- **DigiCert Timestamp Proof:** `receipts/20261212/seal-20261212-0850.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 65.89 | **66.15** | 57.1 / 66.3 / 74.9 | +0.0 MW | +0.0 MW |
| **QLD1** | 58.61 | **59.65** | 52.2 / 59.5 / 67.8 | +0.0 MW | +0.0 MW |
| **SA1** | 43.72 | **43.68** | 27.0 / 44.5 / 57.7 | +0.0 MW | +0.0 MW |
| **TAS1** | 30.64 | **29.59** | 24.2 / 29.6 / 34.9 | +0.0 MW | +0.0 MW |
| **VIC1** | 25.13 | **25.09** | 17.2 / 25.1 / 32.9 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-12 08:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1105` (`v3`: 825 · `v4`: 280)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$425,643.60` vs AEMO Baseline `A$347,294.78` (**+78,348.83**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$416,776.26` vs AEMO Baseline `A$338,851.29` (**+77,924.98**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$9,943.63` vs AEMO Baseline `A$10,988.96` (**-1,045.33**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$408,150.21` (`115.2 MWh`) vs AEMO Baseline `A$328,720.57` (`80.7 MWh`) (**+79,429.64**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.57 | 11.73 | -13.5% |
| QLD1 | 14.55 | 11.23 | -22.8% |
| SA1 | 25.04 | 17.16 | -31.5% |
| TAS1 | 13.43 | 10.57 | -21.3% |
| VIC1 | 17.30 | 13.01 | -24.8% |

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
