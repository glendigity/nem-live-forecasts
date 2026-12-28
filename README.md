# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-28T13:00:00+11:00`
- **Published (Sydney):** `2026-12-28T12:52:08.090137+11:00` (**`+172s`** before interval start)
- **SHA-256 Digest:** `aaccbba394a3545b763b3b47b5d350ced1954fc4090a36af7e906c23e576d062`
- **DigiCert Timestamp Proof:** `receipts/20261228/seal-20261228-1300.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 71.17 | **75.66** | 66.3 / 75.4 / 86.2 | +0.0 MW | +0.0 MW |
| **QLD1** | 69.22 | **71.80** | 63.6 / 71.5 / 81.3 | +0.0 MW | +0.0 MW |
| **SA1** | -8.00 | **-7.69** | -13.5 / -7.9 / -1.3 | +0.0 MW | +0.0 MW |
| **TAS1** | 15.30 | **18.47** | 11.0 / 17.4 / 29.8 | +0.0 MW | +0.0 MW |
| **VIC1** | 14.41 | **16.19** | 9.5 / 15.8 / 24.0 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-28 12:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5251` (`v3`: 825 · `v4`: 1516 · `v5`: 2910)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,124,122.10` vs AEMO Baseline `A$1,745,659.57` (**+378,462.54**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,085,734.28` vs AEMO Baseline `A$1,709,429.72` (**+376,304.56**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$51,212.60` vs AEMO Baseline `A$58,342.47` (**-7,129.87**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,123,806.45` (`276.2 MWh`) vs AEMO Baseline `A$1,759,176.03` (`397.3 MWh`) (**+364,630.41**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.44 | 9.38 | -24.6% |
| QLD1 | 10.54 | 7.92 | -24.9% |
| SA1 | 27.63 | 22.79 | -17.5% |
| TAS1 | 18.80 | 13.08 | -30.5% |
| VIC1 | 22.36 | 16.08 | -28.1% |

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
