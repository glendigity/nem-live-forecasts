# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-27T00:50:00+11:00`
- **Published (Sydney):** `2026-12-27T00:43:06.180495+11:00` (**`+114s`** before interval start)
- **SHA-256 Digest:** `fdd4afa907133055fa4a7dd980fe0ff7614b29dc01c3a62ba2b0bdf7af1e5f65`
- **DigiCert Timestamp Proof:** `receipts/20261227/seal-20261227-0050.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 103.40 | **96.37** | 88.8 / 96.8 / 102.8 | +0.0 MW | +0.0 MW |
| **QLD1** | 86.69 | **87.01** | 80.9 / 87.0 / 93.2 | +100.0 MW | +0.0 MW |
| **SA1** | 101.73 | **102.98** | 92.4 / 102.3 / 116.0 | +0.0 MW | +0.0 MW |
| **TAS1** | 91.88 | **88.95** | 82.4 / 89.2 / 94.4 | +0.0 MW | +0.0 MW |
| **VIC1** | 95.10 | **93.39** | 85.8 / 93.3 / 101.2 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-27 00:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4844` (`v3`: 825 · `v4`: 1516 · `v5`: 2503)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,953,166.57` vs AEMO Baseline `A$1,622,083.90` (**+331,082.67**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,918,192.39` vs AEMO Baseline `A$1,588,544.19` (**+329,648.20**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$49,163.30` vs AEMO Baseline `A$55,375.97` (**-6,212.66**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,995,758.95` (`777.4 MWh`) vs AEMO Baseline `A$1,674,152.26` (`802.9 MWh`) (**+321,606.69**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.75 | 9.55 | -25.1% |
| QLD1 | 10.78 | 8.06 | -25.2% |
| SA1 | 28.96 | 24.05 | -16.9% |
| TAS1 | 19.60 | 13.46 | -31.3% |
| VIC1 | 23.44 | 16.82 | -28.2% |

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
