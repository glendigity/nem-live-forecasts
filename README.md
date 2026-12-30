# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-31T10:20:00+11:00`
- **Published (Sydney):** `2026-12-31T10:12:11.998792+11:00` (**`+169s`** before interval start)
- **SHA-256 Digest:** `3b87fa6ea647ee94a8e95066596518194a7ece27a772977dbd91331f1db237c9`
- **DigiCert Timestamp Proof:** `receipts/20261231/seal-20261231-1020.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 71.17 | **86.02** | 73.0 / 84.4 / 104.3 | +0.0 MW | +0.0 MW |
| **QLD1** | 42.22 | **46.48** | 36.7 / 45.2 / 60.6 | +0.0 MW | +0.0 MW |
| **SA1** | -51.71 | **-23.23** | -49.4 / -22.3 / 0.3 | +0.0 MW | -100.0 MW |
| **TAS1** | 16.56 | **23.16** | 11.6 / 21.0 / 42.6 | +0.0 MW | -100.0 MW |
| **VIC1** | 15.50 | **17.24** | 11.1 / 16.7 / 25.1 | +0.0 MW | +100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-31 10:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6046` (`v3`: 825 · `v4`: 1516 · `v5`: 3705)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,400,529.96` vs AEMO Baseline `A$2,009,065.13` (**+391,464.82**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,355,500.67` vs AEMO Baseline `A$1,967,056.92` (**+388,443.75**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$60,945.94` vs AEMO Baseline `A$69,755.63` (**-8,809.69**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,425,702.95` (`427.8 MWh`) vs AEMO Baseline `A$2,029,055.14` (`142.4 MWh`) (**+396,647.82**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.03 | 9.23 | -23.2% |
| QLD1 | 10.94 | 8.12 | -25.7% |
| SA1 | 26.72 | 21.60 | -19.1% |
| TAS1 | 19.75 | 13.58 | -31.2% |
| VIC1 | 23.06 | 16.56 | -28.2% |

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
