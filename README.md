# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-17T21:50:00+11:00`
- **Published (Sydney):** `2026-12-17T21:42:51.932849+11:00` (**`+129s`** before interval start)
- **SHA-256 Digest:** `448ea1c275d667b967c9a6118bf57e72bcf2edecc8524ec37fb06c96e9c61ac4`
- **DigiCert Timestamp Proof:** `receipts/20261217/seal-20261217-2150.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 147.15 | **164.25** | 140.1 / 162.1 / 194.4 | +0.0 MW | +0.0 MW |
| **QLD1** | 139.50 | **163.37** | 141.1 / 161.2 / 191.1 | +100.0 MW | +0.0 MW |
| **SA1** | 106.38 | **113.08** | 98.1 / 112.3 / 130.2 | +0.0 MW | +0.0 MW |
| **TAS1** | 89.72 | **89.41** | 82.5 / 89.5 / 95.9 | +100.0 MW | +0.0 MW |
| **VIC1** | 56.01 | **52.62** | 35.2 / 53.3 / 67.6 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-17 21:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `2334` (`v3`: 825 · `v4`: 1509)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,153,440.56` vs AEMO Baseline `A$914,661.70` (**+238,778.86**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,136,103.85` vs AEMO Baseline `A$896,991.45` (**+239,112.40**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$28,974.55` vs AEMO Baseline `A$33,767.44` (**-4,792.89**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,145,591.92` (`412.9 MWh`) vs AEMO Baseline `A$950,228.61` (`629.8 MWh`) (**+195,363.31**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.67 | 11.43 | -31.4% |
| QLD1 | 14.74 | 10.73 | -27.2% |
| SA1 | 44.82 | 37.76 | -15.8% |
| TAS1 | 15.85 | 12.22 | -22.9% |
| VIC1 | 16.03 | 12.85 | -19.8% |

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
