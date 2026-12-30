# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-30T11:20:00+11:00`
- **Published (Sydney):** `2026-12-30T11:12:19.154921+11:00` (**`+161s`** before interval start)
- **SHA-256 Digest:** `62c44f03b558eb1c26fae704e7f90575d2eb515a30541dfa0bdd01945ea0fa24`
- **DigiCert Timestamp Proof:** `receipts/20261230/seal-20261230-1120.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 104.68 | **110.31** | 98.5 / 109.4 / 125.2 | +0.0 MW | +0.0 MW |
| **QLD1** | 92.52 | **94.02** | 84.5 / 93.4 / 105.5 | +0.0 MW | +0.0 MW |
| **SA1** | -8.00 | **-8.85** | -15.2 / -8.7 / -3.4 | +0.0 MW | +0.0 MW |
| **TAS1** | 50.09 | **2.80** | -19.4 / 1.4 / 31.3 | +100.0 MW | +100.0 MW |
| **VIC1** | -8.01 | **-7.36** | -12.9 / -7.5 / -1.3 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-30 11:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5781` (`v3`: 825 · `v4`: 1516 · `v5`: 3440)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,335,583.71` vs AEMO Baseline `A$1,943,876.18` (**+391,707.53**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,292,642.73` vs AEMO Baseline `A$1,903,636.06` (**+389,006.67**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$56,770.62` vs AEMO Baseline `A$65,396.80` (**-8,626.18**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,338,460.99` (`275.5 MWh`) vs AEMO Baseline `A$1,955,452.93` (`233.0 MWh`) (**+383,008.06**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.08 | 9.25 | -23.4% |
| QLD1 | 10.73 | 8.05 | -25.0% |
| SA1 | 27.50 | 22.23 | -19.2% |
| TAS1 | 20.05 | 13.74 | -31.4% |
| VIC1 | 23.68 | 17.01 | -28.1% |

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
