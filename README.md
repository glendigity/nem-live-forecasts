# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-11T02:30:00+11:00`
- **Published (Sydney):** `2026-12-11T02:22:10.458877+11:00` (**`+170s`** before interval start)
- **SHA-256 Digest:** `90f95e7f92a59774bda42a48289a49fe31d1dc6fc45f19755faa2f2c74a23cf8`
- **DigiCert Timestamp Proof:** `receipts/20261211/seal-20261211-0230.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 137.67 | **139.76** | 127.7 / 140.0 / 151.6 | +0.0 MW | +0.0 MW |
| **QLD1** | 121.68 | **131.76** | 121.5 / 131.2 / 143.3 | +0.0 MW | +0.0 MW |
| **SA1** | 106.04 | **112.86** | 97.7 / 112.4 / 129.2 | +0.0 MW | +0.0 MW |
| **TAS1** | 85.20 | **85.74** | 79.4 / 86.2 / 90.4 | +0.0 MW | +0.0 MW |
| **VIC1** | 95.33 | **97.18** | 88.2 / 97.3 / 105.8 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-11 02:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `744`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$249,798.37` vs AEMO Baseline `A$195,714.43` (**+54,083.94**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$243,992.75` vs AEMO Baseline `A$190,873.53` (**+53,119.22**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$6,228.35` vs AEMO Baseline `A$6,907.76` (**-679.41**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$232,685.75` (`399.1 MWh`) vs AEMO Baseline `A$203,006.60` (`585.6 MWh`) (**+29,679.15**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.87 | 11.41 | -3.9% |
| QLD1 | 12.26 | 10.28 | -16.1% |
| SA1 | 26.43 | 16.95 | -35.9% |
| TAS1 | 12.04 | 9.59 | -20.3% |
| VIC1 | 13.52 | 10.71 | -20.8% |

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
