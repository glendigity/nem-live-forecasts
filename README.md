# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2027-01-01T04:00:00+11:00`
- **Published (Sydney):** `2027-01-01T03:53:04.559923+11:00` (**`+116s`** before interval start)
- **SHA-256 Digest:** `7c16e3067020f038a5fcc5a97994ad4eaa0f712606368cb3070bd973366aa815`
- **DigiCert Timestamp Proof:** `receipts/20270101/seal-20270101-0400.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 94.43 | **91.73** | 80.4 / 91.6 / 103.7 | +100.0 MW | +0.0 MW |
| **QLD1** | 84.60 | **88.10** | 78.4 / 87.8 / 98.8 | +0.0 MW | +0.0 MW |
| **SA1** | 89.00 | **89.13** | 76.3 / 88.7 / 103.3 | +0.0 MW | +0.0 MW |
| **TAS1** | 89.78 | **88.42** | 76.1 / 88.3 / 101.2 | +0.0 MW | +0.0 MW |
| **VIC1** | 90.38 | **88.75** | 76.9 / 88.6 / 101.3 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-01 03:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6236` (`v3`: 825 · `v4`: 1516 · `v5`: 3895)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,464,217.19` vs AEMO Baseline `A$2,043,489.53` (**+420,727.66**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,418,038.61` vs AEMO Baseline `A$2,000,262.66` (**+417,775.95**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$62,421.19` vs AEMO Baseline `A$71,279.97` (**-8,858.78**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,506,675.08` (`781.7 MWh`) vs AEMO Baseline `A$2,104,378.25` (`852.9 MWh`) (**+402,296.83**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.86 | 9.17 | -22.7% |
| QLD1 | 10.88 | 8.10 | -25.5% |
| SA1 | 26.47 | 21.52 | -18.7% |
| TAS1 | 19.44 | 13.52 | -30.5% |
| VIC1 | 22.59 | 16.24 | -28.1% |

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
