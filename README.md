# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-11T09:35:00+11:00`
- **Published (Sydney):** `2026-12-11T09:27:22.466730+11:00` (**`+158s`** before interval start)
- **SHA-256 Digest:** `bd16696ca6d47072e4a365602a0aaf85f88bfaea72941bb31b436b12d9b7cbb5`
- **DigiCert Timestamp Proof:** `receipts/20261211/seal-20261211-0935.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 54.78 | **56.65** | 46.1 / 56.7 / 67.4 | -100.0 MW | +0.0 MW |
| **QLD1** | 52.94 | **54.48** | 43.9 / 54.1 / 66.8 | -100.0 MW | +0.0 MW |
| **SA1** | -5.24 | **-4.22** | -10.5 / -4.1 / 1.6 | +0.0 MW | +0.0 MW |
| **TAS1** | -7.93 | **-3.51** | -9.9 / -4.9 / 8.2 | +0.0 MW | -100.0 MW |
| **VIC1** | -7.51 | **-3.57** | -11.4 / -4.1 / 6.0 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v4`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-11 09:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v4`):** `3`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$-1,360.59` vs AEMO Baseline `A$-49.15` (**-1,311.44**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$-1,410.59` vs AEMO Baseline `A$-90.82` (**-1,319.77**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$23.51` vs AEMO Baseline `A$22.85` (**+0.65**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$-470.98` (`495.9 MWh`) vs AEMO Baseline `A$-425.54` (`488.2 MWh`) (**-45.44**)
- **Archived prior-schema (`v1`/`v2`/`v3`) intervals (not pooled above):** `1109`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 2.30 | 3.45 | +50.2% |
| QLD1 | 6.15 | 2.11 | -65.6% |
| SA1 | 15.39 | 10.08 | -34.5% |
| TAS1 | 2.78 | 2.11 | -24.2% |
| VIC1 | 0.00 | 1.26 | +126299900.0% |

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
