# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-24T13:45:00+11:00`
- **Published (Sydney):** `2026-12-24T13:37:10.860477+11:00` (**`+170s`** before interval start)
- **SHA-256 Digest:** `568bd97e3163322151b366914e47dabfe58e9041ce24a260d0de79c5b4ac2730`
- **DigiCert Timestamp Proof:** `receipts/20261224/seal-20261224-1345.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 52.15 | **59.99** | 51.3 / 58.7 / 72.6 | +0.0 MW | +0.0 MW |
| **QLD1** | 49.75 | **58.10** | 49.2 / 56.7 / 71.3 | +0.0 MW | +0.0 MW |
| **SA1** | -7.10 | **-7.99** | -13.7 / -7.8 / -3.0 | +0.0 MW | +0.0 MW |
| **TAS1** | -8.80 | **-12.39** | -19.5 / -12.1 / -6.5 | +0.0 MW | +0.0 MW |
| **VIC1** | -8.26 | **-10.76** | -17.0 / -10.4 / -5.9 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-24 13:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4186` (`v3`: 825 · `v4`: 1516 · `v5`: 1845)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,856,162.92` vs AEMO Baseline `A$1,562,868.88` (**+293,294.04**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,824,846.69` vs AEMO Baseline `A$1,532,377.36` (**+292,469.33**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$45,806.54` vs AEMO Baseline `A$51,944.80` (**-6,138.25**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,879,034.85` (`626.0 MWh`) vs AEMO Baseline `A$1,578,157.47` (`279.3 MWh`) (**+300,877.38**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.53 | 9.97 | -26.4% |
| QLD1 | 11.59 | 8.63 | -25.6% |
| SA1 | 32.63 | 27.00 | -17.3% |
| TAS1 | 19.43 | 13.71 | -29.5% |
| VIC1 | 25.25 | 18.11 | -28.3% |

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
