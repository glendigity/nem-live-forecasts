# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-19T05:40:00+11:00`
- **Published (Sydney):** `2026-12-19T05:32:33.270643+11:00` (**`+147s`** before interval start)
- **SHA-256 Digest:** `fe48002607223919d8e379cee7364e8926ce3a9bf1a67c068a6a3efe7912d931`
- **DigiCert Timestamp Proof:** `receipts/20261219/seal-20261219-0540.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 120.00 | **112.13** | 103.0 / 112.5 / 120.0 | +0.0 MW | +0.0 MW |
| **QLD1** | 100.17 | **99.33** | 92.9 / 99.3 / 105.7 | +0.0 MW | +0.0 MW |
| **SA1** | 82.90 | **78.13** | 66.2 / 79.0 / 86.9 | +0.0 MW | +100.0 MW |
| **TAS1** | 73.20 | **69.20** | 59.8 / 70.0 / 75.6 | +0.0 MW | +0.0 MW |
| **VIC1** | 44.26 | **43.12** | 35.3 / 43.0 / 51.1 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-19 05:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2706` (`v3`: 825 · `v4`: 1516 · `v5`: 365)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,243,311.19` vs AEMO Baseline `A$1,018,819.11` (**+224,492.09**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,223,616.15` vs AEMO Baseline `A$998,913.37` (**+224,702.78**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$31,520.49` vs AEMO Baseline `A$36,511.63` (**-4,991.14**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,220,013.92` (`58.8 MWh`) vs AEMO Baseline `A$1,002,082.53` (`78.4 MWh`) (**+217,931.39**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.18 | 11.23 | -30.6% |
| QLD1 | 14.16 | 10.35 | -26.9% |
| SA1 | 40.17 | 33.73 | -16.0% |
| TAS1 | 15.26 | 11.94 | -21.8% |
| VIC1 | 15.54 | 12.53 | -19.4% |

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
