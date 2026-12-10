# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-10T20:50:00+11:00`
- **Published (Sydney):** `2026-12-10T20:42:09.673030+11:00` (**`+171s`** before interval start)
- **SHA-256 Digest:** `de1fd284b4b8cce3a155222e56f457f575d08f958ca13c4646d291b4b8263b86`
- **DigiCert Timestamp Proof:** `receipts/20261210/seal-20261210-2050.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 160.00 | **162.33** | 151.5 / 162.0 / 174.7 | +0.0 MW | +0.0 MW |
| **QLD1** | 174.77 | **191.53** | 178.5 / 189.5 / 210.9 | +0.0 MW | +0.0 MW |
| **SA1** | 116.00 | **123.47** | 113.4 / 121.9 / 138.5 | +0.0 MW | +0.0 MW |
| **TAS1** | 83.79 | **83.65** | 77.8 / 83.5 / 90.0 | +0.0 MW | +0.0 MW |
| **VIC1** | 92.72 | **94.84** | 86.1 / 94.3 / 105.3 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-10 20:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `678`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$188,880.30` vs AEMO Baseline `A$160,464.96` (**+28,415.34**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$183,499.68` vs AEMO Baseline `A$155,824.07` (**+27,675.61**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$5,809.02` vs AEMO Baseline `A$6,451.98` (**-642.97**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$240,358.26` (`860.1 MWh`) vs AEMO Baseline `A$206,236.77` (`802.6 MWh`) (**+34,121.50**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.45 | 11.04 | -3.6% |
| QLD1 | 11.47 | 9.72 | -15.3% |
| SA1 | 27.59 | 17.67 | -35.9% |
| TAS1 | 12.41 | 9.79 | -21.1% |
| VIC1 | 13.79 | 10.84 | -21.4% |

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
