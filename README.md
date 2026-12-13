# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-14T10:55:00+11:00`
- **Published (Sydney):** `2026-12-14T10:47:13.172262+11:00` (**`+167s`** before interval start)
- **SHA-256 Digest:** `0605927c4a3396e3e0c25c2d5b5c89819fd6fd8b0d076688f8a92973b4bb87b9`
- **DigiCert Timestamp Proof:** `receipts/20261214/seal-20261214-1055.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 105.99 | **107.25** | 95.6 / 107.2 / 119.2 | +0.0 MW | +0.0 MW |
| **QLD1** | 90.17 | **91.51** | 82.2 / 91.5 / 101.1 | +0.0 MW | +0.0 MW |
| **SA1** | 40.00 | **43.05** | 26.2 / 42.7 / 61.5 | +0.0 MW | +0.0 MW |
| **TAS1** | 16.31 | **22.69** | 12.2 / 20.2 / 42.1 | +0.0 MW | -100.0 MW |
| **VIC1** | 15.50 | **14.51** | 4.0 / 15.1 / 22.9 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-14 10:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1685` (`v3`: 825 · `v4`: 860)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$631,251.24` vs AEMO Baseline `A$498,583.18` (**+132,668.06**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$618,356.11` vs AEMO Baseline `A$485,940.21` (**+132,415.91**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$19,897.55` vs AEMO Baseline `A$21,630.53` (**-1,732.97**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$619,030.12` (`163.6 MWh`) vs AEMO Baseline `A$483,623.72` (`130.6 MWh`) (**+135,406.40**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.76 | 10.99 | -20.1% |
| QLD1 | 14.14 | 10.60 | -25.1% |
| SA1 | 27.11 | 18.91 | -30.2% |
| TAS1 | 14.08 | 12.06 | -14.3% |
| VIC1 | 17.35 | 13.57 | -21.8% |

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
