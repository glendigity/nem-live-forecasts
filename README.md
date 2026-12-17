# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-18T06:55:00+11:00`
- **Published (Sydney):** `2026-12-18T06:47:14.266152+11:00` (**`+166s`** before interval start)
- **SHA-256 Digest:** `4f8a67f0987eca0e7bc971740dc2f6d935843432ff945aa5caaf2d0657a8ffe7`
- **DigiCert Timestamp Proof:** `receipts/20261218/seal-20261218-0655.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 106.52 | **101.81** | 91.0 / 101.9 / 112.4 | +0.0 MW | +0.0 MW |
| **QLD1** | 105.08 | **104.90** | 93.9 / 104.8 / 115.8 | +0.0 MW | +0.0 MW |
| **SA1** | 66.95 | **29.85** | -2.1 / 28.2 / 67.6 | +0.0 MW | +100.0 MW |
| **TAS1** | 42.30 | **5.34** | -18.0 / 4.6 / 31.2 | +0.0 MW | +0.0 MW |
| **VIC1** | 0.01 | **0.78** | -6.8 / 0.2 / 9.8 | +100.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-18 06:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2439` (`v3`: 825 · `v4`: 1516 · `v5`: 98)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,179,681.12` vs AEMO Baseline `A$952,170.15` (**+227,510.97**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,161,739.83` vs AEMO Baseline `A$933,924.90` (**+227,814.92**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$29,829.05` vs AEMO Baseline `A$34,679.96` (**-4,850.92**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,160,369.75` (`125.0 MWh`) vs AEMO Baseline `A$949,954.10` (`273.7 MWh`) (**+210,415.65**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.58 | 11.35 | -31.6% |
| QLD1 | 14.49 | 10.63 | -26.6% |
| SA1 | 43.37 | 36.50 | -15.8% |
| TAS1 | 15.71 | 12.13 | -22.8% |
| VIC1 | 15.97 | 12.84 | -19.6% |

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
