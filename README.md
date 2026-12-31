# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-31T15:40:00+11:00`
- **Published (Sydney):** `2026-12-31T15:32:24.348583+11:00` (**`+156s`** before interval start)
- **SHA-256 Digest:** `5c42b2cf3e8414c6cf02dcb96eb2c8470fe0ddee744ec5d28dce286f3d1f6db4`
- **DigiCert Timestamp Proof:** `receipts/20261231/seal-20261231-1540.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 80.12 | **83.47** | 72.2 / 82.8 / 96.9 | +0.0 MW | +0.0 MW |
| **QLD1** | 74.99 | **81.95** | 70.8 / 80.5 / 97.9 | +0.0 MW | +0.0 MW |
| **SA1** | -135.00 | **-108.97** | -158.1 / -111.5 / -51.0 | +0.0 MW | +0.0 MW |
| **TAS1** | -10.66 | **-13.68** | -23.9 / -13.1 / -5.4 | -100.0 MW | +0.0 MW |
| **VIC1** | -10.01 | **-14.05** | -24.7 / -13.4 / -5.7 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-31 15:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6102` (`v3`: 825 · `v4`: 1516 · `v5`: 3761)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,438,416.28` vs AEMO Baseline `A$2,036,260.51` (**+402,155.77**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,392,815.19` vs AEMO Baseline `A$1,993,412.61` (**+399,402.59**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$61,299.61` vs AEMO Baseline `A$70,117.80` (**-8,818.19**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,470,770.27` (`734.2 MWh`) vs AEMO Baseline `A$2,074,823.12` (`787.8 MWh`) (**+395,947.14**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.97 | 9.23 | -22.9% |
| QLD1 | 10.98 | 8.16 | -25.7% |
| SA1 | 26.68 | 21.67 | -18.8% |
| TAS1 | 19.73 | 13.67 | -30.7% |
| VIC1 | 22.92 | 16.47 | -28.2% |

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
