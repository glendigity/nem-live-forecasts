# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-14T13:30:00+11:00`
- **Published (Sydney):** `2026-12-14T13:22:12.716740+11:00` (**`+168s`** before interval start)
- **SHA-256 Digest:** `37586a04c76b8f847242bd4b97fbb3d28bb1fb18f8e10dc9952b74464ed8ff33`
- **DigiCert Timestamp Proof:** `receipts/20261214/seal-20261214-1330.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 78.18 | **82.72** | 64.2 / 82.8 / 101.0 | +0.0 MW | +0.0 MW |
| **QLD1** | 69.10 | **71.41** | 52.9 / 72.4 / 86.8 | +0.0 MW | +0.0 MW |
| **SA1** | 242.01 | **189.19** | 88.8 / 188.8 / 298.4 | +0.0 MW | +0.0 MW |
| **TAS1** | 14.98 | **7.74** | -13.5 / 8.2 / 28.2 | +0.0 MW | +0.0 MW |
| **VIC1** | -8.01 | **-3.96** | -16.5 / -4.8 / 11.5 | +0.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-14 13:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1713` (`v3`: 825 · `v4`: 888)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$627,565.73` vs AEMO Baseline `A$498,585.82` (**+128,979.91**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$614,352.01` vs AEMO Baseline `A$485,670.76` (**+128,681.24**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$20,185.02` vs AEMO Baseline `A$22,046.85` (**-1,861.83**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$608,507.83` (`353.7 MWh`) vs AEMO Baseline `A$474,384.60` (`236.8 MWh`) (**+134,123.23**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.85 | 10.99 | -20.7% |
| QLD1 | 14.24 | 10.72 | -24.7% |
| SA1 | 27.05 | 18.90 | -30.1% |
| TAS1 | 14.37 | 12.06 | -16.0% |
| VIC1 | 17.17 | 13.46 | -21.6% |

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
