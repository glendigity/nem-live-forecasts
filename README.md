# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-15T06:10:00+11:00`
- **Published (Sydney):** `2026-12-15T06:02:19.608487+11:00` (**`+161s`** before interval start)
- **SHA-256 Digest:** `63bcfb3217b0c8e12a5da53c03350c09d32a33a2fdc7a56725eddc997e31f4d6`
- **DigiCert Timestamp Proof:** `receipts/20261215/seal-20261215-0610.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 148.30 | **146.31** | 133.8 / 146.5 / 158.3 | +0.0 MW | +0.0 MW |
| **QLD1** | 116.93 | **123.27** | 113.8 / 123.0 / 133.3 | +0.0 MW | +0.0 MW |
| **SA1** | 130.28 | **138.97** | 124.3 / 137.5 / 158.2 | +0.0 MW | +0.0 MW |
| **TAS1** | 118.31 | **119.28** | 110.6 / 119.0 / 128.8 | +100.0 MW | +0.0 MW |
| **VIC1** | 130.50 | **132.64** | 120.2 / 132.1 / 146.5 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-15 06:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1906` (`v3`: 825 · `v4`: 1081)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$633,416.41` vs AEMO Baseline `A$481,351.66` (**+152,064.76**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$619,318.60` vs AEMO Baseline `A$466,979.03` (**+152,339.57**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$22,936.14` vs AEMO Baseline `A$24,771.64` (**-1,835.50**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$647,320.76` (`533.3 MWh`) vs AEMO Baseline `A$481,796.14` (`431.8 MWh`) (**+165,524.62**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 17.17 | 11.71 | -31.8% |
| QLD1 | 14.24 | 10.53 | -26.1% |
| SA1 | 25.94 | 18.30 | -29.5% |
| TAS1 | 14.27 | 11.61 | -18.6% |
| VIC1 | 16.30 | 12.82 | -21.4% |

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
