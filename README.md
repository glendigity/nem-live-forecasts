# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-14T04:30:00+11:00`
- **Published (Sydney):** `2026-12-14T04:22:26.448837+11:00` (**`+154s`** before interval start)
- **SHA-256 Digest:** `cebb2cdf1e4a8196bc32fec56a4cd519ca3fcf239341a1f0e8f0a92c807992f8`
- **DigiCert Timestamp Proof:** `receipts/20261214/seal-20261214-0430.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 166.67 | **152.76** | 135.9 / 153.8 / 166.8 | +0.0 MW | +0.0 MW |
| **QLD1** | 130.87 | **129.39** | 117.5 / 129.8 / 140.0 | +0.0 MW | +0.0 MW |
| **SA1** | 101.02 | **107.19** | 96.9 / 106.4 / 120.0 | +0.0 MW | +0.0 MW |
| **TAS1** | 73.12 | **77.97** | 70.7 / 76.8 / 89.2 | +0.0 MW | +0.0 MW |
| **VIC1** | 77.93 | **82.83** | 73.3 / 82.3 / 93.8 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-14 04:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1611` (`v3`: 825 · `v4`: 786)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$633,880.14` vs AEMO Baseline `A$498,611.34` (**+135,268.79**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$621,242.73` vs AEMO Baseline `A$486,349.84` (**+134,892.89**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$17,698.83` vs AEMO Baseline `A$19,517.32` (**-1,818.49**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$585,808.03` (`75.3 MWh`) vs AEMO Baseline `A$457,188.98` (`109.6 MWh`) (**+128,619.04**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.02 | 11.20 | -20.1% |
| QLD1 | 14.44 | 10.77 | -25.4% |
| SA1 | 27.85 | 19.42 | -30.3% |
| TAS1 | 14.05 | 12.08 | -14.1% |
| VIC1 | 17.53 | 13.74 | -21.6% |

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
