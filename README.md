# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-13T02:40:00+11:00`
- **Published (Sydney):** `2026-12-13T02:32:09.563162+11:00` (**`+171s`** before interval start)
- **SHA-256 Digest:** `1d1c62f68c8101ec37691290eec4b188982adf259dbc0b4ad7f817f53527ddc5`
- **DigiCert Timestamp Proof:** `receipts/20261213/seal-20261213-0240.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 198.89 | **176.67** | 148.2 / 176.1 / 207.6 | +0.0 MW | +0.0 MW |
| **QLD1** | 161.87 | **159.83** | 137.5 / 158.9 / 184.6 | +0.0 MW | +0.0 MW |
| **SA1** | 220.00 | **219.63** | 195.3 / 219.2 / 245.1 | +0.0 MW | +0.0 MW |
| **TAS1** | 186.89 | **171.76** | 129.4 / 173.9 / 208.3 | +0.0 MW | +0.0 MW |
| **VIC1** | 213.65 | **204.08** | 180.8 / 204.3 / 226.9 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-13 02:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1308` (`v3`: 825 · `v4`: 483)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$565,933.97` vs AEMO Baseline `A$456,386.14` (**+109,547.83**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$555,491.27` vs AEMO Baseline `A$446,480.57` (**+109,010.70**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$13,075.50` vs AEMO Baseline `A$14,526.95` (**-1,451.45**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$509,060.34` (`169.3 MWh`) vs AEMO Baseline `A$400,281.86` (`167.0 MWh`) (**+108,778.48**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.03 | 11.62 | -17.2% |
| QLD1 | 14.91 | 11.12 | -25.4% |
| SA1 | 28.57 | 20.48 | -28.3% |
| TAS1 | 14.48 | 12.44 | -14.1% |
| VIC1 | 18.42 | 14.49 | -21.4% |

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
