# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-15T10:55:00+11:00`
- **Published (Sydney):** `2026-12-15T10:47:07.947780+11:00` (**`+173s`** before interval start)
- **SHA-256 Digest:** `46a1e634357408bc1ada5748b2a70c40351e9e7d586d47533b7782185b0e4fdb`
- **DigiCert Timestamp Proof:** `receipts/20261215/seal-20261215-1055.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 109.30 | **112.82** | 101.8 / 112.8 / 124.4 | +0.0 MW | +0.0 MW |
| **QLD1** | 88.63 | **90.71** | 82.5 / 90.5 / 99.7 | +0.0 MW | +0.0 MW |
| **SA1** | 120.44 | **121.04** | 91.5 / 120.2 / 154.8 | +0.0 MW | -100.0 MW |
| **TAS1** | 2.93 | **11.28** | 1.3 / 9.4 / 27.7 | -100.0 MW | +0.0 MW |
| **VIC1** | 2.81 | **10.52** | -1.5 / 9.4 / 25.7 | +0.0 MW | +85.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-15 10:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1960` (`v3`: 825 · `v4`: 1135)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,050,208.23` vs AEMO Baseline `A$918,711.50` (**+131,496.73**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,035,496.45` vs AEMO Baseline `A$903,692.63` (**+131,803.82**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$23,726.36` vs AEMO Baseline `A$27,785.79` (**-4,059.43**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,053,965.12` (`419.2 MWh`) vs AEMO Baseline `A$907,474.10` (`232.5 MWh`) (**+146,491.02**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.87 | 11.57 | -31.5% |
| QLD1 | 13.96 | 10.36 | -25.8% |
| SA1 | 50.85 | 42.83 | -15.8% |
| TAS1 | 14.43 | 11.82 | -18.1% |
| VIC1 | 16.49 | 13.02 | -21.1% |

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
