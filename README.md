# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-15T14:40:00+11:00`
- **Published (Sydney):** `2026-12-15T14:32:10.166059+11:00` (**`+170s`** before interval start)
- **SHA-256 Digest:** `8aeec0157c871afd1704dbcc09c85115cc89fee5eaa3d17923fab79ae1224c55`
- **DigiCert Timestamp Proof:** `receipts/20261215/seal-20261215-1440.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 109.30 | **113.96** | 100.3 / 113.8 / 128.7 | +0.0 MW | -100.0 MW |
| **QLD1** | 93.58 | **92.64** | 81.1 / 93.0 / 103.3 | +0.0 MW | -100.0 MW |
| **SA1** | 170.44 | **148.39** | 85.7 / 153.4 / 199.3 | +0.0 MW | +0.0 MW |
| **TAS1** | 15.05 | **0.55** | -23.4 / 0.0 / 27.4 | +0.0 MW | +0.0 MW |
| **VIC1** | -44.35 | **-17.61** | -37.1 / -18.4 / 3.5 | +0.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-15 14:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `2003` (`v3`: 825 · `v4`: 1178)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,058,204.30` vs AEMO Baseline `A$920,570.44` (**+137,633.86**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,043,003.63` vs AEMO Baseline `A$905,254.07` (**+137,749.56**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$24,099.16` vs AEMO Baseline `A$28,060.77` (**-3,961.61**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,078,076.29` (`629.1 MWh`) vs AEMO Baseline `A$910,695.96` (`227.6 MWh`) (**+167,380.33**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.57 | 11.42 | -31.1% |
| QLD1 | 13.77 | 10.22 | -25.8% |
| SA1 | 50.01 | 42.22 | -15.6% |
| TAS1 | 14.78 | 12.10 | -18.1% |
| VIC1 | 16.82 | 13.25 | -21.2% |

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
