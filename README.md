# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-21T12:45:00+11:00`
- **Published (Sydney):** `2026-12-21T12:37:11.165895+11:00` (**`+169s`** before interval start)
- **SHA-256 Digest:** `f071268bc040947b941f3f18d0f17be89a79b30e35b638f7420526c4a8ca7fa5`
- **DigiCert Timestamp Proof:** `receipts/20261221/seal-20261221-1245.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 70.45 | **63.24** | 48.1 / 64.5 / 74.6 | +100.0 MW | +100.0 MW |
| **QLD1** | 7.33 | **35.07** | 18.8 / 33.9 / 54.4 | +0.0 MW | +0.0 MW |
| **SA1** | 190.00 | **56.64** | -19.3 / 47.8 / 173.7 | +0.0 MW | +0.0 MW |
| **TAS1** | -5.59 | **3.83** | -5.9 / 1.6 / 21.1 | +0.0 MW | +0.0 MW |
| **VIC1** | -16.43 | **-0.63** | -11.3 / -2.0 / 14.1 | +0.0 MW | -100.0 MW |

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
