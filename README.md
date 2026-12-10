# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-11T04:00:00+11:00`
- **Published (Sydney):** `2026-12-11T03:52:06.428742+11:00` (**`+174s`** before interval start)
- **SHA-256 Digest:** `da634238f17f40ce78ed99852b852d1ff57167b20ba34495212e4c0278091871`
- **DigiCert Timestamp Proof:** `receipts/20261211/seal-20261211-0400.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 161.89 | **152.98** | 134.8 / 153.3 / 170.4 | +0.0 MW | +0.0 MW |
| **QLD1** | 144.00 | **148.65** | 132.8 / 148.0 / 166.1 | +0.0 MW | +0.0 MW |
| **SA1** | 122.27 | **118.79** | 107.3 / 118.8 / 129.8 | +0.0 MW | +0.0 MW |
| **TAS1** | 104.23 | **97.84** | 80.9 / 99.0 / 110.8 | +0.0 MW | +0.0 MW |
| **VIC1** | 112.82 | **107.21** | 90.5 / 108.1 / 120.8 | +100.0 MW | +100.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-11 03:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `762`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$253,335.34` vs AEMO Baseline `A$199,080.29` (**+54,255.05**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$247,462.00` vs AEMO Baseline `A$194,206.06` (**+53,255.93**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$6,311.52` vs AEMO Baseline `A$6,992.31` (**-680.79**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$233,372.12` (`359.1 MWh`) vs AEMO Baseline `A$205,173.16` (`549.5 MWh`) (**+28,198.96**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.76 | 11.33 | -3.7% |
| QLD1 | 12.17 | 10.20 | -16.2% |
| SA1 | 26.05 | 16.71 | -35.8% |
| TAS1 | 11.93 | 9.54 | -20.0% |
| VIC1 | 13.37 | 10.58 | -20.9% |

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
