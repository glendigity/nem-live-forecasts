# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-27T07:45:00+11:00`
- **Published (Sydney):** `2026-12-27T07:37:14.527782+11:00` (**`+166s`** before interval start)
- **SHA-256 Digest:** `aac71531d55eadbb0e7d4317ca1031740bd4cfebe9c0742bf258fae142ca12db`
- **DigiCert Timestamp Proof:** `receipts/20261227/seal-20261227-0745.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 51.44 | **37.09** | 21.0 / 37.4 / 52.8 | +0.0 MW | +0.0 MW |
| **QLD1** | -6.00 | **-4.95** | -12.6 / -5.5 / 4.6 | +0.0 MW | +0.0 MW |
| **SA1** | 54.21 | **42.23** | 18.2 / 43.2 / 64.2 | +0.0 MW | +100.0 MW |
| **TAS1** | 55.12 | **50.31** | 32.9 / 51.2 / 64.9 | +0.0 MW | +100.0 MW |
| **VIC1** | 51.59 | **41.44** | 24.2 / 41.6 / 58.4 | +0.0 MW | +100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-27 07:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4923` (`v3`: 825 · `v4`: 1516 · `v5`: 2582)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,018,514.53` vs AEMO Baseline `A$1,670,919.33` (**+347,595.20**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,982,809.07` vs AEMO Baseline `A$1,636,829.63` (**+345,979.44**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$49,396.99` vs AEMO Baseline `A$55,673.64` (**-6,276.64**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,013,163.69` (`17.6 MWh`) vs AEMO Baseline `A$1,679,870.54` (`206.4 MWh`) (**+333,293.15**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.67 | 9.50 | -25.0% |
| QLD1 | 10.73 | 8.01 | -25.4% |
| SA1 | 28.67 | 23.78 | -17.1% |
| TAS1 | 19.36 | 13.31 | -31.2% |
| VIC1 | 23.17 | 16.64 | -28.2% |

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
