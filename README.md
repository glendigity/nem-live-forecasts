# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-24T05:15:00+11:00`
- **Published (Sydney):** `2026-12-24T05:07:10.543540+11:00` (**`+170s`** before interval start)
- **SHA-256 Digest:** `526e22f4eb074b6e023d5d8ae2482dfc4c5c9edc2863ac5fc3d3981728b3c660`
- **DigiCert Timestamp Proof:** `receipts/20261224/seal-20261224-0515.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 103.98 | **101.01** | 93.7 / 101.0 / 108.4 | +0.0 MW | +0.0 MW |
| **QLD1** | 105.10 | **107.90** | 100.3 / 107.5 / 116.6 | +0.0 MW | +0.0 MW |
| **SA1** | 40.35 | **40.77** | 33.5 / 40.5 / 48.8 | +0.0 MW | +0.0 MW |
| **TAS1** | 73.09 | **28.70** | 6.0 / 28.1 / 54.8 | +0.0 MW | +100.0 MW |
| **VIC1** | 0.01 | **1.30** | -3.7 / 0.9 / 7.5 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-24 05:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4088` (`v3`: 825 · `v4`: 1516 · `v5`: 1747)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,856,082.34` vs AEMO Baseline `A$1,555,890.77` (**+300,191.57**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,825,510.00` vs AEMO Baseline `A$1,525,658.83` (**+299,851.17**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$45,204.50` vs AEMO Baseline `A$51,311.24` (**-6,106.73**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,853,396.11` (`447.7 MWh`) vs AEMO Baseline `A$1,563,849.50` (`377.0 MWh`) (**+289,546.61**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.50 | 9.91 | -26.6% |
| QLD1 | 11.59 | 8.63 | -25.5% |
| SA1 | 32.97 | 27.24 | -17.4% |
| TAS1 | 19.47 | 13.79 | -29.2% |
| VIC1 | 25.67 | 18.40 | -28.3% |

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
