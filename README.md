# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-14T09:10:00+11:00`
- **Published (Sydney):** `2026-12-14T09:03:06.763066+11:00` (**`+114s`** before interval start)
- **SHA-256 Digest:** `4a3c849bf88b348b1aecd0f9cfc27865bec8c5c749c789ed7bd6a4bbb9d613d8`
- **DigiCert Timestamp Proof:** `receipts/20261214/seal-20261214-0910.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 107.00 | **107.59** | 95.0 / 107.7 / 119.9 | +0.0 MW | +55.0 MW |
| **QLD1** | 86.53 | **84.10** | 72.9 / 84.8 / 93.1 | +0.0 MW | +0.0 MW |
| **SA1** | 89.50 | **83.27** | 52.3 / 85.8 / 106.3 | +0.0 MW | +100.0 MW |
| **TAS1** | 88.54 | **86.78** | 73.9 / 87.3 / 98.0 | +0.0 MW | +0.0 MW |
| **VIC1** | 86.02 | **66.99** | 36.1 / 67.9 / 95.4 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-14 08:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1662` (`v3`: 825 · `v4`: 837)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$635,868.54` vs AEMO Baseline `A$493,232.96` (**+142,635.58**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$623,108.64` vs AEMO Baseline `A$480,806.04` (**+142,302.60**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$18,693.81` vs AEMO Baseline `A$20,557.50` (**-1,863.69**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$602,652.39` (`42.7 MWh`) vs AEMO Baseline `A$469,545.99` (`130.9 MWh`) (**+133,106.40**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.91 | 11.11 | -20.2% |
| QLD1 | 14.26 | 10.67 | -25.2% |
| SA1 | 27.29 | 19.03 | -30.3% |
| TAS1 | 13.85 | 11.94 | -13.8% |
| VIC1 | 17.29 | 13.55 | -21.7% |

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
