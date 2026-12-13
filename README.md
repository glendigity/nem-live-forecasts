# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-14T00:15:00+11:00`
- **Published (Sydney):** `2026-12-14T00:07:11.334189+11:00` (**`+169s`** before interval start)
- **SHA-256 Digest:** `38c3f72631c435b02ba5732a82fff50d3296363c66f1b62e095040778e52ee57`
- **DigiCert Timestamp Proof:** `receipts/20261214/seal-20261214-0015.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 166.67 | **160.48** | 147.5 / 160.1 / 174.9 | +100.0 MW | +100.0 MW |
| **QLD1** | 134.79 | **137.10** | 126.8 / 136.9 / 148.0 | +0.0 MW | +0.0 MW |
| **SA1** | 135.55 | **139.27** | 126.9 / 138.6 / 153.6 | +0.0 MW | +0.0 MW |
| **TAS1** | 115.20 | **112.35** | 101.8 / 112.2 / 123.6 | +0.0 MW | +0.0 MW |
| **VIC1** | 131.54 | **131.19** | 120.7 / 131.1 / 141.8 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-14 00:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1563` (`v3`: 825 · `v4`: 738)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$601,108.41` vs AEMO Baseline `A$477,206.74` (**+123,901.67**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$588,773.92` vs AEMO Baseline `A$465,156.91` (**+123,617.02**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$17,298.77` vs AEMO Baseline `A$19,031.88` (**-1,733.11**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$586,525.10` (`353.7 MWh`) vs AEMO Baseline `A$456,037.01` (`289.0 MWh`) (**+130,488.09**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.19 | 11.37 | -19.9% |
| QLD1 | 14.62 | 10.94 | -25.2% |
| SA1 | 28.34 | 19.80 | -30.1% |
| TAS1 | 14.19 | 12.19 | -14.1% |
| VIC1 | 17.89 | 14.01 | -21.7% |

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
