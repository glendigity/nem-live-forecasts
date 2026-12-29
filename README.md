# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-30T02:05:00+11:00`
- **Published (Sydney):** `2026-12-30T01:57:13.799410+11:00` (**`+167s`** before interval start)
- **SHA-256 Digest:** `84a307a433f61da853eeb5376daaf65404c5eeda8cde3634bfd61a0c2a11ab27`
- **DigiCert Timestamp Proof:** `receipts/20261230/seal-20261230-0205.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 120.00 | **112.64** | 104.3 / 112.8 / 120.5 | +0.0 MW | +0.0 MW |
| **QLD1** | 118.21 | **118.12** | 109.9 / 117.9 / 126.9 | +0.0 MW | +0.0 MW |
| **SA1** | 73.28 | **48.04** | 19.8 / 48.6 / 76.0 | +100.0 MW | +0.0 MW |
| **TAS1** | 73.12 | **40.67** | 10.8 / 42.8 / 65.4 | +0.0 MW | +0.0 MW |
| **VIC1** | 0.01 | **0.21** | -4.8 / -0.2 / 6.3 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-30 01:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5673` (`v3`: 825 · `v4`: 1516 · `v5`: 3332)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,336,017.83` vs AEMO Baseline `A$1,943,565.40` (**+392,452.42**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,293,403.15` vs AEMO Baseline `A$1,903,546.37` (**+389,856.78**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$56,132.33` vs AEMO Baseline `A$64,105.17` (**-7,972.84**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,324,223.80` (`319.6 MWh`) vs AEMO Baseline `A$1,943,061.89` (`319.3 MWh`) (**+381,161.91**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.20 | 9.30 | -23.8% |
| QLD1 | 10.82 | 8.11 | -25.0% |
| SA1 | 27.57 | 22.28 | -19.2% |
| TAS1 | 19.69 | 13.63 | -30.8% |
| VIC1 | 24.07 | 17.29 | -28.2% |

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
