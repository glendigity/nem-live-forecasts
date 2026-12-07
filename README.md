# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-08T05:05:00+11:00`
- **Published (Sydney):** `2026-12-08T04:57:11.431533+11:00` (**`+169s`** before interval start)
- **SHA-256 Digest:** `9a8883ef76adbed58ebf03cadc747051dd28b2d3e5338784c6cfb8cee5d34214`
- **DigiCert Timestamp Proof:** `receipts/20261208/seal-20261208-0505.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 105.99 | **100.45** | 90.8 / 100.9 / 109.2 | +0.0 MW | +15.0 MW |
| **QLD1** | 95.48 | **95.83** | 88.4 / 96.0 / 103.1 | +0.0 MW | +0.0 MW |
| **SA1** | 101.02 | **94.16** | 84.4 / 94.5 / 103.2 | +20.0 MW | +100.0 MW |
| **TAS1** | 74.14 | **75.06** | 72.0 / 74.7 / 79.5 | +0.0 MW | +0.0 MW |
| **VIC1** | 110.22 | **103.22** | 93.8 / 103.3 / 112.7 | +100.0 MW | +100.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v2`, Strictly Pre-Outcome)

- **Last updated (Sydney):** `2026-12-08 04:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v2` (`input_parity_version=2`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v2`):** `92`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$-53.43` vs AEMO Baseline `A$-23,766.67` (**+23,713.23**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$-691.48` vs AEMO Baseline `A$-24,795.77` (**+24,104.29**)
- **Mark-to-Market Net P&L (incl. SoC inventory):** NEM PricePredict `A$8,608.89` (`613.8 MWh`) vs AEMO Baseline `A$4,407.82` (`865.0 MWh`) (**+4,201.08**)
- **Archived pre-fix (`v1`) intervals (not pooled above):** `144`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 8.55 | 5.89 | -31.1% |
| QLD1 | 6.83 | 5.63 | -17.5% |
| SA1 | 32.57 | 15.37 | -52.8% |
| TAS1 | 9.32 | 8.22 | -11.8% |
| VIC1 | 9.91 | 7.85 | -20.8% |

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
