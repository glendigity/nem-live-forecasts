# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-14T21:10:00+11:00`
- **Published (Sydney):** `2026-12-14T21:02:18.632751+11:00` (**`+162s`** before interval start)
- **SHA-256 Digest:** `3d36f2db7674a043c046605986d51785bb243b7022f5a207edd1c5b361f0e7ed`
- **DigiCert Timestamp Proof:** `receipts/20261214/seal-20261214-2110.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 164.51 | **156.07** | 143.6 / 156.4 / 167.8 | +0.0 MW | +100.0 MW |
| **QLD1** | 138.20 | **142.19** | 132.4 / 141.9 / 152.6 | +0.0 MW | +0.0 MW |
| **SA1** | 315.97 | **197.03** | 144.8 / 199.0 / 245.9 | +100.0 MW | +100.0 MW |
| **TAS1** | 94.00 | **95.62** | 89.2 / 95.5 / 102.6 | +0.0 MW | +0.0 MW |
| **VIC1** | 104.70 | **107.77** | 99.1 / 107.4 / 117.4 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-14 21:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1805` (`v3`: 825 · `v4`: 980)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$616,137.81` vs AEMO Baseline `A$433,700.83` (**+182,436.98**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$602,190.00` vs AEMO Baseline `A$419,744.87` (**+182,445.13**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$21,311.62` vs AEMO Baseline `A$23,149.65` (**-1,838.03**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$648,401.94` (`696.0 MWh`) vs AEMO Baseline `A$487,278.62` (`867.1 MWh`) (**+161,123.32**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 17.63 | 12.01 | -31.9% |
| QLD1 | 14.80 | 10.85 | -26.7% |
| SA1 | 26.83 | 18.99 | -29.2% |
| TAS1 | 14.77 | 11.97 | -19.0% |
| VIC1 | 16.94 | 13.28 | -21.6% |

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
