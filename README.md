# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-19T00:40:00+11:00`
- **Published (Sydney):** `2026-12-19T00:32:08.874254+11:00` (**`+172s`** before interval start)
- **SHA-256 Digest:** `4028a94b0866e638aed45bc660551e06c147ffadab7902aa8f3dd7496b80b5de`
- **DigiCert Timestamp Proof:** `receipts/20261219/seal-20261219-0040.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 126.55 | **120.33** | 110.5 / 120.7 / 129.3 | +0.0 MW | +0.0 MW |
| **QLD1** | 110.05 | **111.25** | 103.7 / 111.2 / 118.9 | +0.0 MW | +0.0 MW |
| **SA1** | 87.54 | **100.83** | 71.0 / 98.6 / 137.4 | +0.0 MW | +0.0 MW |
| **TAS1** | 84.07 | **86.83** | 72.2 / 87.2 / 99.8 | +0.0 MW | +0.0 MW |
| **VIC1** | 70.37 | **78.20** | 58.8 / 77.6 / 98.9 | +100.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-19 00:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2649` (`v3`: 825 · `v4`: 1516 · `v5`: 308)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,230,997.48` vs AEMO Baseline `A$991,995.00` (**+239,002.48**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,211,542.24` vs AEMO Baseline `A$972,394.49` (**+239,147.75**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$31,390.29` vs AEMO Baseline `A$36,305.69` (**-4,915.40**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,211,428.54` (`201.8 MWh`) vs AEMO Baseline `A$998,142.61` (`409.5 MWh`) (**+213,285.94**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.32 | 11.38 | -30.3% |
| QLD1 | 14.40 | 10.51 | -27.0% |
| SA1 | 40.63 | 34.23 | -15.8% |
| TAS1 | 15.42 | 12.03 | -22.0% |
| VIC1 | 15.51 | 12.53 | -19.2% |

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
