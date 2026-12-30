# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-30T14:45:00+11:00`
- **Published (Sydney):** `2026-12-30T14:37:16.102151+11:00` (**`+164s`** before interval start)
- **SHA-256 Digest:** `1f69a138d0eb588b90cc05f5583e9286be34e44c3678415542ea5eb16b6010f8`
- **DigiCert Timestamp Proof:** `receipts/20261230/seal-20261230-1445.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 85.51 | **90.08** | 77.0 / 89.9 / 103.9 | +0.0 MW | +0.0 MW |
| **QLD1** | 78.02 | **80.98** | 66.8 / 80.7 / 96.3 | +0.0 MW | +0.0 MW |
| **SA1** | -14.01 | **-14.54** | -22.2 / -14.2 / -8.1 | +0.0 MW | +0.0 MW |
| **TAS1** | 50.09 | **-15.18** | -40.3 / -17.6 / 21.1 | +0.0 MW | +100.0 MW |
| **VIC1** | -40.03 | **-17.69** | -37.2 / -18.1 / 2.8 | +0.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-30 14:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5821` (`v3`: 825 · `v4`: 1516 · `v5`: 3480)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,325,840.29` vs AEMO Baseline `A$1,940,651.86` (**+385,188.43**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,282,742.23` vs AEMO Baseline `A$1,900,345.07` (**+382,397.16**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$58,017.01` vs AEMO Baseline `A$66,606.90` (**-8,589.89**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,340,205.92` (`389.4 MWh`) vs AEMO Baseline `A$1,958,909.71` (`294.5 MWh`) (**+381,296.21**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.03 | 9.25 | -23.1% |
| QLD1 | 10.73 | 8.04 | -25.0% |
| SA1 | 27.32 | 22.09 | -19.1% |
| TAS1 | 20.02 | 13.68 | -31.7% |
| VIC1 | 23.56 | 16.93 | -28.2% |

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
