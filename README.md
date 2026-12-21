# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-21T13:00:00+11:00`
- **Published (Sydney):** `2026-12-21T12:52:10.657724+11:00` (**`+170s`** before interval start)
- **SHA-256 Digest:** `3ff55bba06ce09396bec22cf27830550c7feccf65e59950b9ea38ef4f475ffd8`
- **DigiCert Timestamp Proof:** `receipts/20261221/seal-20261221-1300.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 53.11 | **48.63** | 35.3 / 49.7 / 58.7 | +0.0 MW | +0.0 MW |
| **QLD1** | 6.90 | **18.84** | 8.8 / 16.7 / 35.6 | +0.0 MW | +0.0 MW |
| **SA1** | 70.49 | **32.65** | -9.7 / 32.8 / 77.2 | +0.0 MW | +0.0 MW |
| **TAS1** | 0.01 | **15.32** | 1.0 / 12.9 / 37.7 | -100.0 MW | -100.0 MW |
| **VIC1** | 0.01 | **14.58** | 1.3 / 13.4 / 31.4 | +0.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-21 12:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3341` (`v3`: 825 · `v4`: 1516 · `v5`: 1000)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,385,289.67` vs AEMO Baseline `A$1,132,469.14` (**+252,820.53**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,361,381.58` vs AEMO Baseline `A$1,108,744.70` (**+252,636.88**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$37,229.77` vs AEMO Baseline `A$43,034.49` (**-5,804.71**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,396,681.41` (`394.6 MWh`) vs AEMO Baseline `A$1,148,065.29` (`265.6 MWh`) (**+248,616.13**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.81 | 10.64 | -28.2% |
| QLD1 | 12.69 | 9.39 | -26.0% |
| SA1 | 34.25 | 28.80 | -15.9% |
| TAS1 | 14.81 | 11.55 | -22.0% |
| VIC1 | 15.71 | 12.08 | -23.1% |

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
