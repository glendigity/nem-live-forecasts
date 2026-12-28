# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-28T23:35:00+11:00`
- **Published (Sydney):** `2026-12-28T23:27:12.255845+11:00` (**`+168s`** before interval start)
- **SHA-256 Digest:** `635755e30af788b6afb050d3631c9ca0525e738365b72578e89cca9dc54ba15d`
- **DigiCert Timestamp Proof:** `receipts/20261228/seal-20261228-2335.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 130.80 | **128.35** | 118.3 / 128.1 / 139.4 | +0.0 MW | +100.0 MW |
| **QLD1** | 118.58 | **127.67** | 117.7 / 126.8 / 140.2 | +0.0 MW | +0.0 MW |
| **SA1** | 123.86 | **129.65** | 115.1 / 129.1 / 146.1 | +0.0 MW | +0.0 MW |
| **TAS1** | 110.22 | **111.25** | 103.5 / 110.9 / 120.3 | +0.0 MW | +0.0 MW |
| **VIC1** | 126.05 | **131.14** | 118.3 / 130.5 / 146.1 | +0.0 MW | +100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-28 23:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5374` (`v3`: 825 · `v4`: 1516 · `v5`: 3033)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,152,098.50` vs AEMO Baseline `A$1,762,755.62` (**+389,342.88**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,112,760.95` vs AEMO Baseline `A$1,725,840.97` (**+386,919.98**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$52,028.99` vs AEMO Baseline `A$59,223.83` (**-7,194.84**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,144,194.22` (`334.9 MWh`) vs AEMO Baseline `A$1,782,693.01` (`476.9 MWh`) (**+361,501.20**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.34 | 9.36 | -24.1% |
| QLD1 | 10.54 | 7.95 | -24.6% |
| SA1 | 28.07 | 22.62 | -19.4% |
| TAS1 | 18.59 | 12.96 | -30.3% |
| VIC1 | 22.07 | 15.90 | -28.0% |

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
