# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-12T19:05:00+11:00`
- **Published (Sydney):** `2026-12-12T18:57:22.223386+11:00` (**`+158s`** before interval start)
- **SHA-256 Digest:** `5feb49b9208f7e7f6e02b51e08cbbf27ad3c70c5f6ddd0d4b4194801126260fb`
- **DigiCert Timestamp Proof:** `receipts/20261212/seal-20261212-1905.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 189.95 | **198.31** | 172.5 / 197.5 / 226.8 | +0.0 MW | +0.0 MW |
| **QLD1** | 195.74 | **226.55** | 196.8 / 223.7 / 264.5 | +0.0 MW | +0.0 MW |
| **SA1** | 400.00 | **427.16** | 344.4 / 420.3 / 531.2 | +0.0 MW | +0.0 MW |
| **TAS1** | 251.67 | **379.13** | 200.7 / 349.3 / 641.7 | +100.0 MW | +0.0 MW |
| **VIC1** | 280.33 | **647.20** | 333.1 / 603.7 / 1041.2 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-12 18:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1216` (`v3`: 825 · `v4`: 391)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$419,192.27` vs AEMO Baseline `A$349,459.64` (**+69,732.63**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$409,273.13` vs AEMO Baseline `A$340,022.40` (**+69,250.73**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$11,327.19` vs AEMO Baseline `A$12,369.73` (**-1,042.54**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$451,708.75` (`687.0 MWh`) vs AEMO Baseline `A$342,146.14` (`491.0 MWh`) (**+109,562.61**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.33 | 11.33 | -15.0% |
| QLD1 | 14.40 | 10.92 | -24.2% |
| SA1 | 27.68 | 19.98 | -27.8% |
| TAS1 | 13.53 | 10.71 | -20.9% |
| VIC1 | 17.50 | 13.09 | -25.2% |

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
