# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2027-01-01T05:15:00+11:00`
- **Published (Sydney):** `2027-01-01T05:08:18.735726+11:00` (**`+102s`** before interval start)
- **SHA-256 Digest:** `da5b16180f59020c2f3db3996905c1d268284dc2cc244ba9f62912845b39011f`
- **DigiCert Timestamp Proof:** `receipts/20270101/seal-20270101-0515.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 99.03 | **86.63** | 75.8 / 87.0 / 96.6 | +0.0 MW | +100.0 MW |
| **QLD1** | 84.25 | **81.03** | 72.4 / 81.0 / 89.6 | +0.0 MW | +100.0 MW |
| **SA1** | 94.46 | **85.07** | 73.0 / 85.4 / 96.1 | +100.0 MW | +100.0 MW |
| **TAS1** | 97.74 | **88.40** | 76.3 / 89.2 / 97.9 | +100.0 MW | +100.0 MW |
| **VIC1** | 96.47 | **86.18** | 75.7 / 86.5 / 95.6 | +100.0 MW | +100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-01 05:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6254` (`v3`: 825 · `v4`: 1516 · `v5`: 3913)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,475,786.30` vs AEMO Baseline `A$2,043,489.53` (**+432,296.78**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,429,466.06` vs AEMO Baseline `A$2,000,262.66` (**+429,203.40**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$62,611.71` vs AEMO Baseline `A$71,555.01` (**-8,943.30**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,503,058.52` (`628.1 MWh`) vs AEMO Baseline `A$2,101,549.35` (`852.9 MWh`) (**+401,509.17**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.85 | 9.16 | -22.7% |
| QLD1 | 10.87 | 8.09 | -25.6% |
| SA1 | 26.42 | 21.47 | -18.7% |
| TAS1 | 19.42 | 13.50 | -30.5% |
| VIC1 | 22.56 | 16.21 | -28.1% |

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
