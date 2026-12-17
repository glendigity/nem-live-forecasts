# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-17T22:00:00+11:00`
- **Published (Sydney):** `2026-12-17T21:52:10.929066+11:00` (**`+170s`** before interval start)
- **SHA-256 Digest:** `20979876a727c893b06b6fee63e0172efe1a123f71676f201a68be8418016774`
- **DigiCert Timestamp Proof:** `receipts/20261217/seal-20261217-2200.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 170.00 | **157.71** | 139.4 / 158.1 / 175.0 | +0.0 MW | +100.0 MW |
| **QLD1** | 157.10 | **156.63** | 140.7 / 156.4 / 172.9 | +100.0 MW | +100.0 MW |
| **SA1** | 116.84 | **117.16** | 97.0 / 117.9 / 134.6 | +0.0 MW | +0.0 MW |
| **TAS1** | 86.71 | **88.18** | 80.0 / 88.1 / 96.8 | +0.0 MW | +0.0 MW |
| **VIC1** | 35.96 | **51.28** | 36.2 / 49.3 / 71.2 | +0.0 MW | +0.0 MW |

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
