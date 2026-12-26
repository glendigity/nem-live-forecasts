# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-26T23:40:00+11:00`
- **Published (Sydney):** `2026-12-26T23:33:42.581760+11:00` (**`+78s`** before interval start)
- **SHA-256 Digest:** `56ae5bf56ac0eea6f566c4b2ac045340e843cc22797b025e9cfdacde3cfe228d`
- **DigiCert Timestamp Proof:** `receipts/20261226/seal-20261226-2340.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 100.29 | **96.45** | 88.9 / 96.5 / 104.2 | +0.0 MW | +0.0 MW |
| **QLD1** | 84.25 | **88.15** | 81.5 / 87.8 / 95.8 | +0.0 MW | +0.0 MW |
| **SA1** | 90.53 | **90.69** | 80.8 / 90.4 / 101.5 | +0.0 MW | +0.0 MW |
| **TAS1** | 88.58 | **87.38** | 80.7 / 87.5 / 93.6 | +100.0 MW | +0.0 MW |
| **VIC1** | 87.95 | **87.12** | 79.4 / 87.0 / 95.3 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-26 23:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4826` (`v3`: 825 · `v4`: 1516 · `v5`: 2485)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,942,273.78` vs AEMO Baseline `A$1,621,254.04` (**+321,019.73**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,907,432.93` vs AEMO Baseline `A$1,587,722.67` (**+319,710.26**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$49,106.12` vs AEMO Baseline `A$55,296.44` (**-6,190.32**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,994,904.35` (`922.0 MWh`) vs AEMO Baseline `A$1,671,877.99` (`812.0 MWh`) (**+323,026.36**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.78 | 9.57 | -25.1% |
| QLD1 | 10.80 | 8.08 | -25.2% |
| SA1 | 29.03 | 24.11 | -17.0% |
| TAS1 | 19.66 | 13.49 | -31.4% |
| VIC1 | 23.50 | 16.87 | -28.2% |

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
