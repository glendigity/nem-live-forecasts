# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-09T23:10:00+11:00`
- **Published (Sydney):** `2026-12-09T23:02:10.415392+11:00` (**`+170s`** before interval start)
- **SHA-256 Digest:** `e6f8509e7d8070ee778f1c49abf9c9f19345e388ac8a47a647fc1deffdf1632f`
- **DigiCert Timestamp Proof:** `receipts/20261209/seal-20261209-2310.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 113.73 | **116.44** | 105.5 / 115.8 / 129.7 | +0.0 MW | +0.0 MW |
| **QLD1** | 105.10 | **113.02** | 104.0 / 112.0 / 125.2 | +0.0 MW | +0.0 MW |
| **SA1** | 99.49 | **76.24** | 43.2 / 76.3 / 109.2 | +0.0 MW | +0.0 MW |
| **TAS1** | 31.52 | **15.89** | -0.2 / 15.0 / 35.1 | +0.0 MW | +0.0 MW |
| **VIC1** | 34.33 | **24.29** | 7.9 / 23.2 / 43.5 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-09 22:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `414`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$121,518.11` vs AEMO Baseline `A$102,411.06` (**+19,107.06**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$118,111.66` vs AEMO Baseline `A$99,456.40` (**+18,655.26**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$3,466.62` vs AEMO Baseline `A$4,011.24` (**-544.62**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$151,392.18` (`998.2 MWh`) vs AEMO Baseline `A$124,875.08` (`905.3 MWh`) (**+26,517.10**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 10.47 | 10.00 | -4.5% |
| QLD1 | 10.34 | 8.35 | -19.3% |
| SA1 | 18.55 | 12.86 | -30.6% |
| TAS1 | 13.55 | 10.79 | -20.4% |
| VIC1 | 14.09 | 11.25 | -20.2% |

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
