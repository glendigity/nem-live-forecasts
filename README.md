# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-25T10:45:00+11:00`
- **Published (Sydney):** `2026-12-25T10:37:18.682062+11:00` (**`+162s`** before interval start)
- **SHA-256 Digest:** `70ffdc100d247ae555ce223a481bc12aed513dad2712d3adc53154482a7e7b1c`
- **DigiCert Timestamp Proof:** `receipts/20261225/seal-20261225-1045.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 12.53 | **16.63** | 9.1 / 15.8 / 27.3 | +0.0 MW | +0.0 MW |
| **QLD1** | -6.00 | **-8.95** | -13.2 / -8.7 / -5.4 | +0.0 MW | +0.0 MW |
| **SA1** | -15.45 | **-22.42** | -47.8 / -19.2 / -7.3 | +0.0 MW | +0.0 MW |
| **TAS1** | -179.56 | **-56.55** | -93.0 / -56.4 / -24.5 | +0.0 MW | +0.0 MW |
| **VIC1** | -167.03 | **-78.31** | -139.7 / -70.6 / -41.0 | +0.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-25 10:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4426` (`v3`: 825 · `v4`: 1516 · `v5`: 2085)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,900,195.89` vs AEMO Baseline `A$1,588,663.36` (**+311,532.53**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,867,491.15` vs AEMO Baseline `A$1,556,947.68` (**+310,543.47**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$46,921.43` vs AEMO Baseline `A$53,046.63` (**-6,125.21**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,915,126.00` (`501.5 MWh`) vs AEMO Baseline `A$1,610,016.27` (`392.1 MWh`) (**+305,109.73**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.17 | 9.78 | -25.7% |
| QLD1 | 11.32 | 8.42 | -25.6% |
| SA1 | 31.15 | 25.81 | -17.1% |
| TAS1 | 19.26 | 13.73 | -28.7% |
| VIC1 | 24.80 | 17.81 | -28.2% |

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
