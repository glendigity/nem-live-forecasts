# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-15T10:00:00+11:00`
- **Published (Sydney):** `2026-12-15T09:52:07.620747+11:00` (**`+173s`** before interval start)
- **SHA-256 Digest:** `956ef326f8d026e7f7723df4ed75e105d97322075fb8e3d70a65f75d7dee6e34`
- **DigiCert Timestamp Proof:** `receipts/20261215/seal-20261215-1000.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 109.24 | **108.32** | 96.4 / 108.6 / 119.4 | +0.0 MW | +0.0 MW |
| **QLD1** | 88.34 | **88.04** | 79.3 / 88.0 / 97.0 | +0.0 MW | +0.0 MW |
| **SA1** | 384.00 | **207.96** | 97.4 / 198.6 / 364.7 | +0.0 MW | +100.0 MW |
| **TAS1** | -7.31 | **-1.47** | -11.5 / -3.1 / 14.5 | -100.0 MW | -100.0 MW |
| **VIC1** | -44.35 | **-13.94** | -31.2 / -14.3 / 3.8 | +0.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-15 09:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1948` (`v3`: 825 · `v4`: 1123)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,047,157.01` vs AEMO Baseline `A$902,771.61` (**+144,385.40**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,032,559.39` vs AEMO Baseline `A$887,886.90` (**+144,672.49**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$23,597.95` vs AEMO Baseline `A$27,660.11` (**-4,062.15**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,056,951.16` (`342.4 MWh`) vs AEMO Baseline `A$901,829.42` (`194.1 MWh`) (**+155,121.74**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.96 | 11.62 | -31.5% |
| QLD1 | 14.02 | 10.40 | -25.8% |
| SA1 | 50.50 | 42.38 | -16.1% |
| TAS1 | 14.44 | 11.83 | -18.1% |
| VIC1 | 16.51 | 13.06 | -20.9% |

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
