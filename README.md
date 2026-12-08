# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-09T03:10:00+11:00`
- **Published (Sydney):** `2026-12-09T03:02:08.710792+11:00` (**`+172s`** before interval start)
- **SHA-256 Digest:** `be0e4a5641756a2865fed6527bd6533b3c5b6e9b1a0d3a0e7dd231affe1b7a2f`
- **DigiCert Timestamp Proof:** `receipts/20261209/seal-20261209-0310.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 83.72 | **83.52** | 77.4 / 83.4 / 90.3 | +0.0 MW | +0.0 MW |
| **QLD1** | 72.76 | **76.25** | 70.8 / 75.9 / 82.6 | +0.0 MW | +0.0 MW |
| **SA1** | 76.23 | **79.45** | 72.6 / 78.7 / 88.8 | +0.0 MW | +0.0 MW |
| **TAS1** | 73.14 | **73.48** | 67.8 / 73.8 / 78.1 | +100.0 MW | +0.0 MW |
| **VIC1** | 75.60 | **76.16** | 69.4 / 75.9 / 83.6 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-09 03:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `185`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$30,035.08` vs AEMO Baseline `A$27,172.25` (**+2,862.83**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$28,673.11` vs AEMO Baseline `A$25,903.67` (**+2,769.43**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$1,911.95` vs AEMO Baseline `A$2,168.63` (**-256.68**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$64,634.08` (`949.4 MWh`) vs AEMO Baseline `A$49,217.08` (`779.2 MWh`) (**+15,417.00**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 9.06 | 7.99 | -11.8% |
| QLD1 | 7.46 | 6.18 | -17.2% |
| SA1 | 8.59 | 5.40 | -37.1% |
| TAS1 | 19.77 | 12.42 | -37.2% |
| VIC1 | 18.60 | 11.84 | -36.3% |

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
