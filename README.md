# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2027-01-01T17:10:00+11:00`
- **Published (Sydney):** `2027-01-01T17:03:34.715441+11:00` (**`+86s`** before interval start)
- **SHA-256 Digest:** `55bbcc03ec0390ac14c2eb5861092d7ce29db775cf744e2473a26f62423c1fb8`
- **DigiCert Timestamp Proof:** `receipts/20270101/seal-20270101-1710.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | -5.14 | **1.72** | -4.5 / 0.6 / 11.8 | -100.0 MW | -100.0 MW |
| **QLD1** | -5.00 | **4.48** | -4.4 / 2.0 / 21.3 | -100.0 MW | -100.0 MW |
| **SA1** | -73.00 | **-40.73** | -70.0 / -40.7 / -12.0 | +0.0 MW | +0.0 MW |
| **TAS1** | -25.56 | **-25.69** | -35.1 / -26.2 / -14.4 | +0.0 MW | +0.0 MW |
| **VIC1** | -24.07 | **-26.22** | -35.0 / -26.1 / -17.9 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-01 16:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6361` (`v3`: 825 · `v4`: 1516 · `v5`: 4020)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,539,287.09` vs AEMO Baseline `A$2,096,406.25` (**+442,880.85**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,491,736.17` vs AEMO Baseline `A$2,052,172.52` (**+439,563.64**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$63,376.67` vs AEMO Baseline `A$72,257.89` (**-8,881.22**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,555,112.83` (`692.9 MWh`) vs AEMO Baseline `A$2,124,430.42` (`610.6 MWh`) (**+430,682.42**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.76 | 9.11 | -22.6% |
| QLD1 | 10.78 | 8.02 | -25.6% |
| SA1 | 26.60 | 21.53 | -19.1% |
| TAS1 | 19.32 | 13.50 | -30.1% |
| VIC1 | 22.46 | 16.06 | -28.5% |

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
