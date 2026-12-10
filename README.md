# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-11T06:15:00+11:00`
- **Published (Sydney):** `2026-12-11T06:07:07.896831+11:00` (**`+173s`** before interval start)
- **SHA-256 Digest:** `9f0021602f6b7cded882f52b3b3aa420d3dd37b4da77cace3c1cdc11c5cc95b0`
- **DigiCert Timestamp Proof:** `receipts/20261211/seal-20261211-0615.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 299.77 | **221.53** | 173.8 / 223.2 / 265.3 | +100.0 MW | +100.0 MW |
| **QLD1** | 270.05 | **220.91** | 174.7 / 221.5 / 264.4 | +0.0 MW | +100.0 MW |
| **SA1** | 161.51 | **156.41** | 123.2 / 156.1 / 188.6 | +100.0 MW | +100.0 MW |
| **TAS1** | 98.89 | **104.39** | 90.4 / 104.5 / 117.4 | +0.0 MW | +0.0 MW |
| **VIC1** | 34.33 | **89.61** | 56.3 / 89.2 / 120.5 | +100.0 MW | -100.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-11 06:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `792`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$269,572.13` vs AEMO Baseline `A$219,438.65` (**+50,133.47**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$263,567.95` vs AEMO Baseline `A$214,272.76` (**+49,295.19**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$6,462.77` vs AEMO Baseline `A$7,144.10` (**-681.33**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$223,979.90` (`217.2 MWh`) vs AEMO Baseline `A$201,643.24` (`383.6 MWh`) (**+22,336.65**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.82 | 11.32 | -4.2% |
| QLD1 | 12.27 | 10.28 | -16.2% |
| SA1 | 25.52 | 16.45 | -35.5% |
| TAS1 | 11.86 | 9.53 | -19.7% |
| VIC1 | 13.30 | 10.58 | -20.4% |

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
