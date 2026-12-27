# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-27T18:45:00+11:00`
- **Published (Sydney):** `2026-12-27T18:37:13.783276+11:00` (**`+167s`** before interval start)
- **SHA-256 Digest:** `061d6b984c12bbc515537aae8f8d666e698ecb58cfdcab46b775f87c8298188e`
- **DigiCert Timestamp Proof:** `receipts/20261227/seal-20261227-1845.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 94.78 | **96.82** | 87.1 / 97.1 / 105.7 | +0.0 MW | +0.0 MW |
| **QLD1** | 93.09 | **106.20** | 95.2 / 105.5 / 119.6 | +0.0 MW | +0.0 MW |
| **SA1** | 82.04 | **82.62** | 70.4 / 82.7 / 94.6 | -100.0 MW | +0.0 MW |
| **TAS1** | 87.69 | **88.14** | 79.9 / 88.4 / 95.2 | +0.0 MW | +0.0 MW |
| **VIC1** | 85.19 | **88.89** | 77.7 / 89.0 / 99.8 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-27 18:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5049` (`v3`: 825 · `v4`: 1516 · `v5`: 2708)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,028,328.55` vs AEMO Baseline `A$1,683,651.89` (**+344,676.66**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,991,211.41` vs AEMO Baseline `A$1,648,255.38` (**+342,956.03**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$50,419.62` vs AEMO Baseline `A$56,894.61` (**-6,474.99**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,083,612.52` (`952.1 MWh`) vs AEMO Baseline `A$1,738,951.63` (`866.4 MWh`) (**+344,660.89**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.59 | 9.48 | -24.7% |
| QLD1 | 10.68 | 8.00 | -25.0% |
| SA1 | 28.14 | 23.37 | -17.0% |
| TAS1 | 19.16 | 13.30 | -30.6% |
| VIC1 | 22.79 | 16.44 | -27.9% |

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
