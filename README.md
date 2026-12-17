# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-17T14:10:00+11:00`
- **Published (Sydney):** `2026-12-17T14:02:45.336956+11:00` (**`+135s`** before interval start)
- **SHA-256 Digest:** `8189b1f70271bf06b81a4dc41310460564afc89538dd69636ae7771d5c40b758`
- **DigiCert Timestamp Proof:** `receipts/20261217/seal-20261217-1410.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 51.00 | **72.76** | 50.1 / 72.0 / 97.7 | -100.0 MW | -100.0 MW |
| **QLD1** | 43.39 | **64.81** | 41.8 / 63.4 / 92.7 | -100.0 MW | -100.0 MW |
| **SA1** | -9.11 | **-9.54** | -19.2 / -8.5 / -3.5 | +0.0 MW | +0.0 MW |
| **TAS1** | 73.02 | **-2.31** | -24.7 / -5.2 / 32.2 | +0.0 MW | +100.0 MW |
| **VIC1** | -19.99 | **-22.71** | -38.8 / -21.1 / -11.4 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-17 13:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `2241` (`v3`: 825 · `v4`: 1416)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,140,935.41` vs AEMO Baseline `A$936,242.71` (**+204,692.70**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,124,253.82` vs AEMO Baseline `A$919,248.94` (**+205,004.88**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$28,415.89` vs AEMO Baseline `A$33,177.50` (**-4,761.61**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,129,721.83` (`272.1 MWh`) vs AEMO Baseline `A$929,478.56` (`290.4 MWh`) (**+200,243.27**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.25 | 11.21 | -31.0% |
| QLD1 | 14.02 | 10.31 | -26.5% |
| SA1 | 46.41 | 39.12 | -15.7% |
| TAS1 | 14.87 | 12.34 | -17.0% |
| VIC1 | 16.28 | 13.08 | -19.7% |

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
