# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-25T01:05:00+11:00`
- **Published (Sydney):** `2026-12-25T00:57:48.896964+11:00` (**`+132s`** before interval start)
- **SHA-256 Digest:** `18d84f32c94e11a8ae0e227e01f0d0f86d47210dd4b1567a86860b06a7773956`
- **DigiCert Timestamp Proof:** `receipts/20261225/seal-20261225-0105.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 76.77 | **69.33** | 61.5 / 69.7 / 76.3 | +0.0 MW | +0.0 MW |
| **QLD1** | 70.49 | **67.83** | 61.1 / 68.0 / 73.8 | +0.0 MW | +0.0 MW |
| **SA1** | 31.16 | **44.54** | 29.2 / 43.7 / 62.3 | +0.0 MW | +0.0 MW |
| **TAS1** | 73.06 | **32.68** | -1.6 / 35.3 / 62.0 | +0.0 MW | +100.0 MW |
| **VIC1** | 7.06 | **33.65** | 12.6 / 33.8 / 53.7 | +100.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-25 00:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4311` (`v3`: 825 · `v4`: 1516 · `v5`: 1970)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,880,688.15` vs AEMO Baseline `A$1,577,651.38` (**+303,036.77**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,848,700.08` vs AEMO Baseline `A$1,546,594.03` (**+302,106.05**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$46,396.25` vs AEMO Baseline `A$52,545.72` (**-6,149.48**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,894,716.59` (`676.8 MWh`) vs AEMO Baseline `A$1,593,461.02` (`638.0 MWh`) (**+301,255.57**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.30 | 9.82 | -26.1% |
| QLD1 | 11.48 | 8.52 | -25.8% |
| SA1 | 31.81 | 26.34 | -17.2% |
| TAS1 | 19.27 | 13.70 | -28.9% |
| VIC1 | 24.92 | 17.92 | -28.1% |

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
