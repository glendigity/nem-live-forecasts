# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-10T05:00:00+11:00`
- **Published (Sydney):** `2026-12-10T04:52:11.808834+11:00` (**`+169s`** before interval start)
- **SHA-256 Digest:** `c137bf346b56b0e91002bd5207e9bfcf29d8f5d59eb6cad400430fa08eede088`
- **DigiCert Timestamp Proof:** `receipts/20261210/seal-20261210-0500.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 146.10 | **136.87** | 124.0 / 137.7 / 147.5 | +100.0 MW | +100.0 MW |
| **QLD1** | 130.90 | **130.28** | 120.1 / 130.4 / 139.8 | +100.0 MW | +0.0 MW |
| **SA1** | 57.95 | **60.66** | 53.8 / 59.7 / 70.5 | +0.0 MW | +0.0 MW |
| **TAS1** | 0.08 | **1.51** | -1.0 / 1.1 / 5.5 | +0.0 MW | +0.0 MW |
| **VIC1** | 0.01 | **3.57** | -1.0 / 2.7 / 10.8 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-10 04:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `486`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$125,065.27` vs AEMO Baseline `A$103,582.95` (**+21,482.32**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$121,587.73` vs AEMO Baseline `A$100,561.63` (**+21,026.11**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$3,702.37` vs AEMO Baseline `A$4,270.04` (**-567.67**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$153,309.84` (`963.4 MWh`) vs AEMO Baseline `A$126,015.35` (`883.1 MWh`) (**+27,294.50**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 10.44 | 9.71 | -7.0% |
| QLD1 | 10.16 | 8.05 | -20.7% |
| SA1 | 18.35 | 12.57 | -31.5% |
| TAS1 | 12.21 | 9.83 | -19.4% |
| VIC1 | 12.78 | 10.54 | -17.5% |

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
