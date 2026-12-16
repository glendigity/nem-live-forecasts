# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-16T19:15:00+11:00`
- **Published (Sydney):** `2026-12-16T19:07:39.022775+11:00` (**`+141s`** before interval start)
- **SHA-256 Digest:** `ecafdcc9fe0a3a697b659930d78a269f5fed902a85cbac2c26372f51de9d2a37`
- **DigiCert Timestamp Proof:** `receipts/20261216/seal-20261216-1915.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 146.32 | **147.68** | 134.0 / 147.3 / 162.9 | +0.0 MW | +0.0 MW |
| **QLD1** | 149.80 | **164.96** | 150.2 / 163.5 / 184.5 | +100.0 MW | +0.0 MW |
| **SA1** | 140.15 | **180.33** | 150.7 / 176.1 / 222.8 | +0.0 MW | -100.0 MW |
| **TAS1** | 128.49 | **138.35** | 115.3 / 137.9 / 163.1 | +100.0 MW | +0.0 MW |
| **VIC1** | 139.95 | **158.10** | 138.9 / 155.7 / 184.8 | +0.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-16 19:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `2024` (`v3`: 825 · `v4`: 1199)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,063,650.83` vs AEMO Baseline `A$906,992.49` (**+156,658.35**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,048,244.27` vs AEMO Baseline `A$891,381.11` (**+156,863.16**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$24,205.83` vs AEMO Baseline `A$28,134.58` (**-3,928.74**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,074,864.10` (`635.0 MWh`) vs AEMO Baseline `A$915,272.90` (`409.2 MWh`) (**+159,591.21**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.54 | 11.46 | -30.7% |
| QLD1 | 14.14 | 10.32 | -27.0% |
| SA1 | 49.72 | 42.05 | -15.4% |
| TAS1 | 14.80 | 12.12 | -18.1% |
| VIC1 | 16.76 | 13.19 | -21.3% |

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
