# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2027-01-02T15:40:00+11:00`
- **Published (Sydney):** `2027-01-02T15:32:58.935459+11:00` (**`+122s`** before interval start)
- **SHA-256 Digest:** `3c6ae9ffc28fa9278221874e1a0852ce09105065a7344564577cc77613f46e70`
- **DigiCert Timestamp Proof:** `receipts/20270102/seal-20270102-1540.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | -8.71 | **-6.86** | -11.3 / -7.2 / -1.3 | +0.0 MW | +0.0 MW |
| **QLD1** | -8.00 | **-6.91** | -10.8 / -7.4 / -1.4 | -100.0 MW | +0.0 MW |
| **SA1** | -466.01 | **-255.03** | -480.5 / -225.4 / -109.4 | +0.0 MW | +0.0 MW |
| **TAS1** | -5.96 | **-45.13** | -72.0 / -43.9 / -19.5 | +0.0 MW | +0.0 MW |
| **VIC1** | -91.05 | **-50.39** | -81.2 / -49.5 / -22.2 | -100.0 MW | -17.6 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-02 15:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6614` (`v3`: 825 · `v4`: 1516 · `v5`: 4273)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,621,006.17` vs AEMO Baseline `A$2,145,934.01` (**+475,072.16**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,571,745.08` vs AEMO Baseline `A$2,100,330.14` (**+471,414.94**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$65,272.42` vs AEMO Baseline `A$74,703.16` (**-9,430.74**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,637,017.50` (`650.9 MWh`) vs AEMO Baseline `A$2,175,033.30` (`614.7 MWh`) (**+461,984.20**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.52 | 8.92 | -22.6% |
| QLD1 | 10.51 | 7.84 | -25.4% |
| SA1 | 26.05 | 21.15 | -18.8% |
| TAS1 | 18.99 | 13.25 | -30.2% |
| VIC1 | 21.95 | 15.63 | -28.8% |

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
