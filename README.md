# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-10T16:40:00+11:00`
- **Published (Sydney):** `2026-12-10T16:33:02.451937+11:00` (**`+118s`** before interval start)
- **SHA-256 Digest:** `6429e5df29a27e22d374cb2b0f2a89046d53d15ec1e2c7e331e154ce7b47372d`
- **DigiCert Timestamp Proof:** `receipts/20261210/seal-20261210-1640.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 76.68 | **80.54** | 65.9 / 80.3 / 96.0 | +0.0 MW | +0.0 MW |
| **QLD1** | 78.51 | **88.33** | 73.3 / 86.3 / 110.5 | +0.0 MW | +0.0 MW |
| **SA1** | -3.50 | **-3.54** | -12.1 / -2.9 / 2.7 | -100.0 MW | +0.0 MW |
| **TAS1** | -58.56 | **-19.65** | -46.6 / -19.5 / 6.4 | +0.0 MW | +0.0 MW |
| **VIC1** | -60.00 | **-53.03** | -66.7 / -53.2 / -39.0 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-10 16:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `630`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$179,188.71` vs AEMO Baseline `A$167,474.46` (**+11,714.25**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$174,277.70` vs AEMO Baseline `A$163,260.04` (**+11,017.66**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$5,000.78` vs AEMO Baseline `A$5,551.77` (**-550.98**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$191,262.34` (`778.3 MWh`) vs AEMO Baseline `A$176,480.16` (`710.4 MWh`) (**+14,782.18**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.42 | 10.72 | -6.1% |
| QLD1 | 10.98 | 8.99 | -18.1% |
| SA1 | 27.44 | 17.23 | -37.2% |
| TAS1 | 12.15 | 9.37 | -22.9% |
| VIC1 | 13.37 | 10.64 | -20.4% |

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
