# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2027-01-01T21:45:00+11:00`
- **Published (Sydney):** `2027-01-01T21:37:16.450442+11:00` (**`+164s`** before interval start)
- **SHA-256 Digest:** `31d5823ab37627c8cfc8a88948895eeec343697ae4930fd83372bbda432462de`
- **DigiCert Timestamp Proof:** `receipts/20270101/seal-20270101-2145.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 79.95 | **77.51** | 71.4 / 77.6 / 83.3 | +100.0 MW | +0.0 MW |
| **QLD1** | 78.51 | **81.70** | 75.7 / 81.4 / 88.5 | +0.0 MW | +0.0 MW |
| **SA1** | 75.19 | **76.63** | 68.6 / 76.3 / 85.7 | +0.0 MW | +0.0 MW |
| **TAS1** | 81.05 | **80.12** | 73.4 / 80.3 / 86.1 | +0.0 MW | +0.0 MW |
| **VIC1** | 79.53 | **78.26** | 71.1 / 78.3 / 85.2 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-01 21:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6420` (`v3`: 825 · `v4`: 1516 · `v5`: 4079)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,553,117.78` vs AEMO Baseline `A$2,097,598.16` (**+455,519.61**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,505,131.29` vs AEMO Baseline `A$2,053,011.50` (**+452,119.79**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$63,794.68` vs AEMO Baseline `A$72,602.60` (**-8,807.93**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,597,959.80` (`877.1 MWh`) vs AEMO Baseline `A$2,152,840.36` (`852.4 MWh`) (**+445,119.43**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.71 | 9.06 | -22.6% |
| QLD1 | 10.73 | 8.00 | -25.4% |
| SA1 | 26.48 | 21.42 | -19.1% |
| TAS1 | 19.25 | 13.46 | -30.1% |
| VIC1 | 22.41 | 15.98 | -28.7% |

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
