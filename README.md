# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-17T16:10:00+11:00`
- **Published (Sydney):** `2026-12-17T16:02:10.348284+11:00` (**`+170s`** before interval start)
- **SHA-256 Digest:** `5330797f715af5c34b00e081126880eb2a179852618da6bcb2f901fd4efcf7ef`
- **DigiCert Timestamp Proof:** `receipts/20261217/seal-20261217-1610.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 115.27 | **139.99** | 111.4 / 137.8 / 176.0 | +0.0 MW | -100.0 MW |
| **QLD1** | 103.84 | **132.16** | 102.6 / 128.5 / 173.7 | +0.0 MW | -100.0 MW |
| **SA1** | -7.10 | **-7.84** | -17.0 / -6.8 / -2.7 | +0.0 MW | +0.0 MW |
| **TAS1** | 73.03 | **14.58** | -12.9 / 15.6 / 41.5 | +0.0 MW | +100.0 MW |
| **VIC1** | -5.09 | **-5.23** | -12.2 / -4.6 / -0.6 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-17 16:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `2270` (`v3`: 825 · `v4`: 1445)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,140,049.94` vs AEMO Baseline `A$931,442.44` (**+208,607.51**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,123,288.24` vs AEMO Baseline `A$914,381.99` (**+208,906.24**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$28,612.71` vs AEMO Baseline `A$33,379.67` (**-4,766.95**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,116,021.75` (`300.8 MWh`) vs AEMO Baseline `A$917,899.75` (`335.1 MWh`) (**+198,122.00**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.72 | 11.43 | -31.6% |
| QLD1 | 14.69 | 10.69 | -27.3% |
| SA1 | 45.82 | 38.64 | -15.7% |
| TAS1 | 15.58 | 12.36 | -20.7% |
| VIC1 | 16.14 | 12.99 | -19.6% |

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
