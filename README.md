# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-23T09:30:00+11:00`
- **Published (Sydney):** `2026-12-23T09:22:14.332254+11:00` (**`+166s`** before interval start)
- **SHA-256 Digest:** `aee9fe3908f0f4ac5a9dd314751720de45bbfab8bb996f310e65c27623eee281`
- **DigiCert Timestamp Proof:** `receipts/20261223/seal-20261223-0930.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 71.17 | **72.82** | 63.4 / 72.4 / 83.8 | +0.0 MW | +0.0 MW |
| **QLD1** | 65.50 | **67.08** | 58.8 / 66.7 / 76.6 | +0.0 MW | +0.0 MW |
| **SA1** | -7.10 | **-8.57** | -13.2 / -8.4 / -4.4 | +0.0 MW | +0.0 MW |
| **TAS1** | 101.15 | **76.80** | 53.9 / 78.4 / 94.6 | +100.0 MW | +100.0 MW |
| **VIC1** | 56.88 | **56.67** | 33.2 / 57.0 / 78.9 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-23 09:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3855` (`v3`: 825 · `v4`: 1516 · `v5`: 1514)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,829,817.49` vs AEMO Baseline `A$1,545,372.06` (**+284,445.43**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,800,624.06` vs AEMO Baseline `A$1,516,415.18` (**+284,208.88**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$44,258.96` vs AEMO Baseline `A$50,334.65` (**-6,075.69**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,833,014.81` (`224.9 MWh`) vs AEMO Baseline `A$1,543,100.18` (`50.9 MWh`) (**+289,914.64**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.78 | 10.01 | -27.4% |
| QLD1 | 11.83 | 8.79 | -25.7% |
| SA1 | 34.65 | 28.57 | -17.5% |
| TAS1 | 17.68 | 13.88 | -21.5% |
| VIC1 | 26.96 | 19.23 | -28.7% |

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
