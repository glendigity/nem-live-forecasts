# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-30T16:20:00+11:00`
- **Published (Sydney):** `2026-12-30T16:12:15.075533+11:00` (**`+165s`** before interval start)
- **SHA-256 Digest:** `dfed1ad25dd3d1b9c4b8431557616703c25136e95b3015d85f5d3ef96fb63e71`
- **DigiCert Timestamp Proof:** `receipts/20261230/seal-20261230-1620.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 93.10 | **93.96** | 74.5 / 94.6 / 111.8 | +0.0 MW | +0.0 MW |
| **QLD1** | 85.49 | **153.77** | 100.3 / 149.7 / 217.9 | +0.0 MW | -100.0 MW |
| **SA1** | -15.42 | **-15.80** | -23.1 / -15.3 / -10.3 | +0.0 MW | -100.0 MW |
| **TAS1** | -21.36 | **-2.46** | -19.7 / -6.6 / 28.8 | +0.0 MW | +0.0 MW |
| **VIC1** | -19.99 | **-10.77** | -22.4 / -11.5 / 3.5 | -100.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-30 16:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5838` (`v3`: 825 · `v4`: 1516 · `v5`: 3497)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,315,303.52` vs AEMO Baseline `A$1,936,126.44` (**+379,177.07**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,271,985.85` vs AEMO Baseline `A$1,895,619.66` (**+376,366.19**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$58,133.11` vs AEMO Baseline `A$66,719.90` (**-8,586.79**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,342,188.93` (`591.8 MWh`) vs AEMO Baseline `A$1,959,715.09` (`478.8 MWh`) (**+382,473.84**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.02 | 9.26 | -23.0% |
| QLD1 | 10.73 | 8.04 | -25.1% |
| SA1 | 27.26 | 22.04 | -19.1% |
| TAS1 | 20.01 | 13.66 | -31.7% |
| VIC1 | 23.51 | 16.89 | -28.2% |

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
