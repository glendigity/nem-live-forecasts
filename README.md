# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-15T09:40:00+11:00`
- **Published (Sydney):** `2026-12-15T09:33:29.172289+11:00` (**`+91s`** before interval start)
- **SHA-256 Digest:** `be5b8750958e13b698c209c2fdd5214961484364185727a08f28d177eb4a21a9`
- **DigiCert Timestamp Proof:** `receipts/20261215/seal-20261215-0940.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 107.85 | **107.64** | 96.2 / 107.8 / 118.9 | +0.0 MW | +0.0 MW |
| **QLD1** | 86.12 | **86.52** | 77.7 / 86.5 / 95.8 | +0.0 MW | +0.0 MW |
| **SA1** | 286.89 | **124.53** | 61.4 / 123.0 / 201.3 | +0.0 MW | +100.0 MW |
| **TAS1** | 15.07 | **19.26** | 10.3 / 17.4 / 35.1 | +0.0 MW | -100.0 MW |
| **VIC1** | -44.35 | **-6.67** | -24.8 / -7.5 / 12.8 | +0.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-15 09:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1942` (`v3`: 825 · `v4`: 1117)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,048,922.72` vs AEMO Baseline `A$903,248.89` (**+145,673.83**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,034,420.10` vs AEMO Baseline `A$888,446.26` (**+145,973.83**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$23,539.61` vs AEMO Baseline `A$25,591.68` (**-2,052.08**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,043,200.00` (`311.6 MWh`) vs AEMO Baseline `A$887,474.36` (`182.8 MWh`) (**+155,725.64**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 17.00 | 11.64 | -31.6% |
| QLD1 | 14.06 | 10.43 | -25.8% |
| SA1 | 50.54 | 42.39 | -16.1% |
| TAS1 | 14.36 | 11.77 | -18.0% |
| VIC1 | 16.47 | 13.03 | -20.9% |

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
