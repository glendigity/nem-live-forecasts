# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-12T05:05:00+11:00`
- **Published (Sydney):** `2026-12-12T04:57:15.821562+11:00` (**`+165s`** before interval start)
- **SHA-256 Digest:** `04c6dd07c35552838f0546b3142bdb4d632b3f4e5dc7c4ff1ec30b78a7894e6e`
- **DigiCert Timestamp Proof:** `receipts/20261212/seal-20261212-0505.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 157.00 | **159.47** | 147.7 / 159.2 / 172.1 | +0.0 MW | +0.0 MW |
| **QLD1** | 153.67 | **165.54** | 153.9 / 164.6 / 180.0 | +0.0 MW | +0.0 MW |
| **SA1** | 139.61 | **146.92** | 132.9 / 146.4 / 162.6 | +0.0 MW | +100.0 MW |
| **TAS1** | 114.47 | **114.86** | 106.1 / 115.1 / 123.0 | +0.0 MW | +0.0 MW |
| **VIC1** | 123.90 | **123.50** | 111.1 / 123.9 / 134.5 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-12 04:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1059` (`v3`: 825 · `v4`: 234)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$419,452.36` vs AEMO Baseline `A$315,102.53` (**+104,349.83**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$410,934.64` vs AEMO Baseline `A$306,940.21` (**+103,994.43**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$9,497.85` vs AEMO Baseline `A$10,498.46` (**-1,000.62**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$358,588.44` (`109.9 MWh`) vs AEMO Baseline `A$286,799.89` (`302.1 MWh`) (**+71,788.55**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.40 | 11.78 | -12.0% |
| QLD1 | 14.33 | 11.18 | -22.0% |
| SA1 | 24.88 | 16.75 | -32.7% |
| TAS1 | 13.50 | 10.58 | -21.6% |
| VIC1 | 17.45 | 13.10 | -24.9% |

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
