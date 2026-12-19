# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-19T16:10:00+11:00`
- **Published (Sydney):** `2026-12-19T16:02:08.867028+11:00` (**`+172s`** before interval start)
- **SHA-256 Digest:** `68f6d099ead9f10a364dd14d27e012c7618cff1e194180ccfd9898dd1bd01e67`
- **DigiCert Timestamp Proof:** `receipts/20261219/seal-20261219-1610.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 64.30 | **67.54** | 53.5 / 67.0 / 83.7 | +0.0 MW | -100.0 MW |
| **QLD1** | 52.00 | **54.93** | 43.7 / 54.2 / 68.6 | -100.0 MW | -100.0 MW |
| **SA1** | -9.15 | **-13.81** | -26.7 / -12.1 / -7.0 | +0.0 MW | +0.0 MW |
| **TAS1** | -11.50 | **-12.97** | -23.8 / -12.7 / -3.0 | +0.0 MW | +0.0 MW |
| **VIC1** | -12.60 | **-12.51** | -19.5 / -12.4 / -6.2 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-19 15:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2819` (`v3`: 825 · `v4`: 1516 · `v5`: 478)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,264,310.20` vs AEMO Baseline `A$1,040,386.52` (**+223,923.68**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,244,057.81` vs AEMO Baseline `A$1,019,809.46` (**+224,248.34**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$32,460.90` vs AEMO Baseline `A$37,369.85` (**-4,908.94**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,270,484.16` (`391.2 MWh`) vs AEMO Baseline `A$1,051,897.60` (`421.0 MWh`) (**+218,586.55**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 15.94 | 11.21 | -29.7% |
| QLD1 | 13.84 | 10.15 | -26.6% |
| SA1 | 38.96 | 32.86 | -15.7% |
| TAS1 | 15.00 | 11.94 | -20.4% |
| VIC1 | 15.36 | 12.59 | -18.0% |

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
