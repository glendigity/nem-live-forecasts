# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-27T00:30:00+11:00`
- **Published (Sydney):** `2026-12-27T00:22:27.865827+11:00` (**`+153s`** before interval start)
- **SHA-256 Digest:** `30a8d7260bb9fad4a4a0393b7ab6e6eb3198277747dfd96cbfa57d52ca18e33f`
- **DigiCert Timestamp Proof:** `receipts/20261227/seal-20261227-0030.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 114.23 | **98.68** | 86.1 / 99.4 / 109.6 | +0.0 MW | +100.0 MW |
| **QLD1** | 93.09 | **89.90** | 80.2 / 90.1 / 98.9 | +100.0 MW | +0.0 MW |
| **SA1** | 110.44 | **104.52** | 92.5 / 104.4 / 116.9 | +100.0 MW | +100.0 MW |
| **TAS1** | 92.06 | **88.07** | 80.4 / 88.3 / 94.9 | +0.0 MW | +0.0 MW |
| **VIC1** | 106.00 | **97.25** | 87.5 / 97.5 / 106.1 | +100.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-27 00:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4838` (`v3`: 825 · `v4`: 1516 · `v5`: 2497)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,946,271.18` vs AEMO Baseline `A$1,621,254.04` (**+325,017.13**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,911,380.33` vs AEMO Baseline `A$1,587,722.67` (**+323,657.66**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$49,140.27` vs AEMO Baseline `A$55,342.66` (**-6,202.40**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,994,814.15` (`867.8 MWh`) vs AEMO Baseline `A$1,672,265.39` (`812.0 MWh`) (**+322,548.76**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.76 | 9.56 | -25.1% |
| QLD1 | 10.79 | 8.07 | -25.2% |
| SA1 | 28.98 | 24.07 | -16.9% |
| TAS1 | 19.62 | 13.47 | -31.4% |
| VIC1 | 23.46 | 16.84 | -28.2% |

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
